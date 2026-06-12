# Research: sources/cargo/credential/cargo-credential-wincred/Cargo.toml

## Purpose
Defines the published `cargo-credential-wincred` helper for storing Cargo tokens in Windows Credential Manager.

## Important APIs/Data Structures
The manifest depends on `cargo-credential` everywhere and on `windows-sys` with credential-related Win32 feature flags only on Windows targets. It also specifies an MSRV.

## Control Flow
Build-time flow conditionally includes Win32 credential bindings, while non-Windows builds still compile the crate with an unsupported fallback implementation.

## Dependencies
Depends on `cargo-credential`, plus `windows-sys` with `Win32_Foundation` and `Win32_Security_Credentials` features on Windows.

## Integration Points
The target-specific dependency configuration matches the source's conditional Win32 implementation.

## Risks
The crate's behavior is highly platform-specific, and manifest-level correctness depends on enabling the exact Windows API features the source uses.

## Test/Build Signals
The Windows-specific dependency stanza and MSRV annotation are the strongest structural signals.
