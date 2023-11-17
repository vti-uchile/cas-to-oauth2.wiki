## Description

This is a project that implements an authentication interface designed to translate between the Central Authentication Service (CAS v2.0) protocol and OAuth 2.0 with OpenID. This project facilitates the integration of systems using CAS with an OAuth2 server, providing a robust and versatile solution for managing authentications and authorizations in complex environments.

## Technologies
 - Go: The primary language used for backend development.
 - Gin: A web framework used in Go for handling HTTP requests.
 - MongoDB: The database used for storing relevant information.

## Requirements

 - Install Go v1.21.1.
 - Install and configure MongoDB.

## Data Model (no relational)

### Collection: ticketGrantingTickets

 - _id : Object ID
 - tgt : Cookie's hash for TGT [TGT-hash]
 - username : Username of logged user
 - expires : Cookie expiration time

### Collection: serviceTickets

 - _id : Object OpenID
 - username : Username of logged user
 - isDirect : Boolean that indicates if the authentication for the service ticket was direct or not
 - expires : Service Ticket(ST) expiration time
 - ticket : Hash for service ticket [ST-hash]
 - service: Service URL for which the service ticket was issued

## Sequence Diagram

```plantuml
@startuml
actor User
entity "Application"
entity "CAS-to-OAuth2"
entity "OAuth2 Server"

User -> "Application": Accesses the application
"Application" -> "CAS-to-OAuth2": Requests CAS authentication
"CAS-to-OAuth2" --> "Application": Validates user session

alt Invalid Session
  "CAS-to-OAuth2" -> "OAuth2 Server": Redirects for login
  "OAuth2 Server" --> User: Authenticates the user
  User -> "OAuth2 Server": Enters credentials
  "OAuth2 Server" --> "CAS-to-OAuth2": Returns authorization code
else Valid Session
  "CAS-to-OAuth2" --> "Application": Delivers TGT and ST
end

"CAS-to-OAuth2" --> "Application": Generates and delivers TGT and ST
"Application" --> User: Establishes user session
@enduml
```

## Architecture

### C4 Model

#### Level 1: Context

```plantuml
@startuml "CAS to OAuth2 - Context Diagram"
!include <C4/C4_Container>

Person(user, "User", "User requiring authentication.")
System_Boundary(cas_oauth2, "CAS to OAuth2") {
    System_Ext(oauth2, "OAuth2 Server", "Provides authentication and authorization.")
}
System_Ext(client, "Client Application", "Interacts with CAS to OAuth2 for user authentication.")

Rel(user, cas_oauth2, "Uses for authentication")
Rel(client, cas_oauth2, "Requests CAS authentication")
Rel(cas_oauth2, oauth2, "Delegates authentication to")

@enduml
```

#### Level 2: Containers

```plantuml
@startuml "CAS to OAuth2 - Container Diagram"
!include <C4/C4_Container>

System_Boundary(cas_oauth2, "CAS to OAuth2") {
    Container(web_app, "Web Application", "Go, Gin framework", "Handles CAS authentication requests and redirects.")
    Container(auth_service, "Authentication Service", "Go", "Processes OAuth2 authentication and generates TGT and ST.")
    ContainerDb(database, "Database", "MongoDB", "Stores session and token information.")
}

System_Ext(oauth2, "OAuth2 Server", "Provides authentication and authorization.")
System_Ext(client, "Client Application", "Interacts with the CAS to OAuth2 system for user authentication.")

Rel(client, web_app, "Requests CAS authentication")
Rel(web_app, oauth2, "Delegates OAuth2 authentication")
Rel(oauth2, auth_service, "Authenticates and obtains tokens")
Rel(auth_service, database, "Stores and retrieves session data")
Rel(auth_service, client, "Return CAS response")

@enduml
```

#### Level 3: Components

```plantuml
@startuml "CAS to OAuth2 - Component Diagram for Web Application"
!include <C4/C4_Component>

Container_Boundary(web_app, "Web Application") {
    Component(login_endpoint, "Login Endpoint", "Handles initial authentication requests.")
    Component(oauth2_callback, "OAuth2 Callback Endpoint", "Handles OAuth2 server responses.")
    Component(service_validate_endpoint, "Service Validate Endpoint", "Validates service tickets.")
    Component(logout_endpoint, "Logout Endpoint", "Handles user logout.")
    Component(session_manager, "Session Manager", "Manages user sessions.")
}

System_Ext(client, "Client Application", "Interacts with the CAS to OAuth2 system for user authentication.")
System_Ext(oauth2, "OAuth2 Server", "Provides authentication and authorization.")
ContainerDb(database, "Database", "MongoDB", "Stores session and token information.")

Rel(client, web_app, "Requests CAS authentication")
Rel(login_endpoint, oauth2, "Redirects to for authentication")
Rel(oauth2, oauth2_callback, "Receives authorization code")
Rel(session_manager, database, "Reads/Writes session data")
Rel(service_validate_endpoint, session_manager, "Queries session data")
Rel(oauth2_callback, session_manager, "Start user session")
Rel(logout_endpoint, session_manager, "Ends user sessions")

@enduml
```