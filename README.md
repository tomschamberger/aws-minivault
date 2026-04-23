# AWS mini vault

This CLI tool can be used to create temporary AWS credentials from long-term user credentials.

* It encrypts the long-term credentials and stores them in a file.
* It uses STS to assume a specific role and passes the short-term credentials to anther command. 
* It is implemented in Rust and uses minimal dependencies.


