# Lab 12. 1 

By Uchenna Williams 


## Response questions

Why re-format the data before sending it to the client?
Re-formatting the data allows the API to provide only the information the client actually needs. By sending a clean and minimal response, the API becomes easier to use, reduces unnecessary data transfer, and encapsulates details of the external service.

Why send a generic error message in the catch block?
Sending a generic error message prevents exposing internal details about the server or third-party libraries. Detailed error objects can leak sensitive information and confuse clients and aid hackers. A simple message provides clear feedback while keeping the API more secure and professional.

How could this be modified to support different languages?
If the external API supported languages via a query parameter, the route could read a value from req.query.language and append it to the axios request URL. This would allow clients to request facts in different coding languages dynamically.

Link:
https://github.com/unw10181/lab12.2