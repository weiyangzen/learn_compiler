# Research: sources/cargo/credential/cargo-credential-wincred/src/lib.rs

## Purpose
Implements a Windows Credential Manager backend for Cargo registry tokens, with an unsupported stub on non-Windows platforms.

## Important APIs/Data Structures
The Windows module defines `WindowsCredential`, helper functions `wstr` and `target_name`, and uses Win32 types like `CREDENTIALW`, `PWSTR`, and constants such as `ERROR_NOT_FOUND`, `CRED_TYPE_GENERIC`, and `CRED_PERSIST_LOCAL_MACHINE`.

## Control Flow
`perform` dispatches on the Cargo `Action`. `Get` converts the registry URL into a target name, calls `CredReadW`, maps `ERROR_NOT_FOUND` to `Error::NotFound`, reads the credential blob as UTF-8, and frees the credential with `CredFree`. `Login` reads the token from Cargo and calls `CredWriteW` with a generic credential entry. `Logout` calls `CredDeleteW` and maps not-found status similarly. Non-Windows builds export `UnsupportedCredential`.

## Dependencies
Uses the `cargo-credential` library and Windows APIs from `windows-sys`.

## Integration Points
This provider bridges Cargo's JSON credential protocol to Windows' native credential storage. It depends on `read_token` from the shared helper library for login input and on Win32 credential APIs for persistence.

## Risks
The FFI boundary and pointer usage are the main risks, especially around wide-string construction, blob lifetimes, and error interpretation. The helper also assumes UTF-8 token bytes when reading back credential blobs.

## Test/Build Signals
There are no in-file tests. The conditional compilation and explicit Win32 not-found mapping are the key behavioral signals.
