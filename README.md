# simpleMYSQLPHPtest
A simple PHP script to test a LAMP build for Apache, MySQL and PHP functionality.

This script serves as a lightweight diagnostic tool to verify the integration and functionality of a standard LAMP Stack environment. 
It was built and validated on an Ubuntu Server running Apache2, MySQL, and PHP.

Validation Objectives
When executed, the script systematically confirms the operational status of three core components:

Apache Web Server: Successful execution of the script confirms that Apache is active and correctly routing inbound web requests.

PHP Processing Engine: Clean output presentation indicates that the PHP module is properly attached to the web server and executing code blocks.

MySQL Database Connectivity: The script tests localized database authentication on localhost using the following administrative parameters:

User: root

Password: supers3cret!1234 (Note: These credentials must be updated to align with your specific environment configurations).

Technical Guardrails & Constraints
⚠️ Error Handling Notice: This script is an atomic functionality test and does not include robust try-catch blocks or exception handling. Any infrastructure misconfiguration—such as invalid database credentials, network translation issues, or offline services—will result in an unhandled exception and trigger an HTTP 500 Internal Server Error.

This utility is strictly designed for safe isolation testing to establish an operational baseline. It should be removed from the web root directory once connectivity is verified.

tim&tchoua (13 July 2026)
