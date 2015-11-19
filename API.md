# Open Badge System

The Open Badge System provides the following API, through which other weSPOT components can award (Mobile Inquiry Coordination Client) or display (Personal Inquiry Manager) badges.

## Create Badge

### Request

This method enables the creation of new badge.

    REST URL
    POST /rest/badges

Parameters

Except context all the others are based on Open Badge spec

* context (mandatory) Inquiry identifier
* version (mandatory) Badge version number
* name (mandatory) Badge name
* image (mandatory) URL to the badge image
* criteria (mandatory) Explanation of the criteria that leads to awarding the badge

Example post message

    {
      "context": "123",
      "version": "1.0.0",
      "name": "Explorer",
      "image": "http://urlofyourbadge.com/testbadgeimage.png",
      "description": "Has displayed expertise in hand-made badge creation.",
      "criteria": "http://etec.hawaii.edu"
    }
 

### Response

    HTTP/1.1 200 OK
    
    {
     "id": "5001"
     }

 

### Example

Use the following curl ctatement to make a command line request
 

    curl -H "Content-Type:application/json" \
     -H "Accept:application/json" \
     -H "Authorization: yourAuthorizationKey" \
     -d '{ "context":"123", "version": "1.0.0", "name": "Explorer", "image":    "http://urlofyourbadge.com/testbadgeimage.png",  "description": "Has displayed expertise in hand-made badge creation.", "criteria": "http://etec.hawaii.edu"}' \
    https://openbadgesapi.appspot.com/rest/badges

## Retrieve Badge by Identifier

### Request

This method enables retrieving a badge by it's identifier.

    REST URL
    GET /rest/badges/badgeIdentifier/{badgeId}

Parameters

* badgeId (mandatory) The identifier of the badge
Response

{
     "id": 40001,
     "context": "inquiryidentifier",
     "jsonBadge": {
         "criteria": "/badges/html5-basic",
         "issuer": {
             "name": "WeSPOT",
             "origin": "http://wespot.net/",
             "org": "weSPOT aims at propagating scientific inquiry as the approach for science learning and teaching in combination with today's
 curricula and teaching practices. It lowers the threshold for linking everyday life with science teaching in schools by technology.",
             "contact": "info@wespot.net"
         },
         "description": "Well done! You scored 75% on the test.",
         "name": "Passed phase 6!-",
         "image": "/img/badges/wespot_phase6_badge.png",
         "version": "1.0"
     }
 }

 

Example

Use the following curl ctatement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Accept:application/json" \
 -H "Authorization: yourAuthorizationKey" \
 https://openbadgesapi.appspot.com/rest/badges/badgeIdentifier/123
 

 

Retrieve Badge by Context

Request

 

REST URL
GET /rest/badges/context/{context}
Parameters

 

context (mandatory) Inquiry identifier
resumptionToken (optional) Token to retrieve the next batch of results. Use this token in combination with the same parameters as specified in the original request.
Response

[
    {
"id":40001,
"context":"inquiryidentifier",
"jsonBadge":
{
"criteria":"/badges/html5-basic",
"issuer":{
"name":"WeSPOT","origin":"http://wespot.net/",
"org":"weSPOT aims at propagating scientific inquiry as the approach for science learning and teaching in combination with today's curricula and teaching practices. It lowers the threshold for linking everyday life with science teaching in schools by technology.",
"contact":"info@wespot.net"
},
"description":"Well done! You scored 75% on the test.",
"name":"Passed phase 6!-",
"image":"/img/badges/wespot_phase6_badge.png",
"version":"1.0"
}
}
]
 

Example

Use the following curl statement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Accept:application/json" \
 -H "Authorization: hhvm2g2fgf9m7tgv3ucl5hdml7" \
 https://openbadgesapi.appspot.com/rest/badges/context/123
 

Award Badge

Request

This method enables awarding a badge to a user.

REST URL
POST /rest/badges/badgeId/{badgeId}/award
Parameters

Except context all the others are based on Open Badge spec

badgeId (mandatory) Identifier of the badge that will be awarded
recepient (mandatory) user identifier from the user that will be warded with the badge with id=badgeId
evidence (mandatory) Ideally, this character string represents the event ids that explain why the badge has been awarded.
Example post message

{
    "badgeId": "40001",
    "recipient": "learner.name@gmail.com",
    "evidence": "http://google.com"
}
 

Response

HTTP/1.1 200 OK
 
{
   "award_id": "50001"
}
 
Example

Use the following curl statement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Accept:application/json" \
 -H "Authorization: yourAuthorizationKey" \
 -d '{ "context":"123", "version": "1.0.0", "name": "Explorer", "image": "http://urlofyourbadge.com/testbadgeimage.png", "description": "Has displayed expertise in hand-made badge creation.", "criteria": "http://etec.hawaii.edu"}' \
 https://openbadgesapi.appspot.com/rest/badges
 

 

Get Awarded Badge by badge id

Request

This method enables retrieving a list of awarded badges given the badge id.

REST URL
GET /rest/badges/badgeId/{badgeId}/awarded
Parameters

 

badgeId (mandatory) The badge for that can be awarded to users
from (optional) Return only badges that were awarded after this POSIX timestamp
resumptionToken (optional ) Token to retrieve the next badge of results. Use this token in combination with the same parameters as specified in the original request.
Response

 

[
  {
  "award_id":40001,
   "badge_id":50001,
   "username":"earner.name@gmail.com",
   "starttime":1386850905883,
   "context":"inquiryidentifier",
   "jsonBadge":
   {
    "evidence":"http://google.com",
    "badge":
    {
     "issuer":
     {
      "name":"WeSPOT",
      "origin":"http://wespot.net/",
      "org":"weSPOT aims at propagating scientific inquiry as the approach for science learning and teaching in combination with today's curricula and teaching practices. It lowers the threshold for linking everyday life with science teaching in schools by technology.",
      "contact":"info@wespot.net"
     },
     "criteria":"/badges/html5-basic",
     "description":"Well done! You scored 75% on the test.",
     "name":"Passed phase 6!-",
     "image":"/img/badges/wespot_phase6_badge.png",
     "version":"1.0"
    },
    "issued_on":"Thu Dec 12 12:21:45 UTC 2013",
    "recipient":"earner.name@gmail.com"
   }
  }
 ]
 
Example

Use the following curl statement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Content-Type:application/json" -H "Accept:application/json" \
 -H "Authorization: hhvm2g2fgf9m7tgv3ucl5hdml7" \
 https://openbadgesapi.appspot.com/rest/badges/badgeId/somebadgeId/awarded?from=0
 

 

Get Awarded Badges for User

Request

This method enables retrieving all badges awarded to a user.

REST URL
GET /rest/badges/user/{userId}/awarded
Parameters

 

userId (mandatory) The user for which awarded badges are returned
from (optional) Return only badges that were awarded after this POSIX timestamp
resumptionToken (optional ) Token to retrieve the next badge of results. Use this token in combination with the same parameters as specified in the original request.
Response

Same response than previous call

 

Example

Use the following curl statement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Content-Type:application/json" -H "Accept:application/json" \
 -H "Authorization: hhvm2g2fgf9m7tgv3ucl5hdml7" \
 https://openbadgesapi.appspot.com/rest/badges/user/google_105939139551108473521/awarded
 

 

Get Awarded Badges by Context

Request

This method enables retrieving all badges awarded to a user.

REST URL
POST /rest/badges/context/{context}/awarded
Parameters

Except context all the others are based on Open Badge spec

context (mandatory) The context (Inquiry identifier) for which awarded badges are returned
from (optional) Return only badges that were awarded after this POSIX timestamp
resumptionToken (optional ) Token to retrieve the next badge of results. Use this token in combination with the same parameters as specified in the original request.
Response

Same than previous call

 

Example

Use the following curl statement to make a command line request

 

curl -H "Content-Type:application/json" \
 -H "Content-Type:application/json" -H "Accept:application/json" \
 -H "Authorization: hhvm2g2fgf9m7tgv3ucl5hdml7" \
 https://openbadgesapi.appspot.com/rest/badges/context/12345/awarded
 

 