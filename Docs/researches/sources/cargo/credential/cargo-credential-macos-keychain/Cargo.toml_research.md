# Research: sources/cargo/credential/cargo-credential-macos-keychain/Cargo.toml

## Purpose
Defines the published `cargo-credential-macos-keychain` helper for storing Cargo tokens in the macOS keychain.

## Important APIs/Data Structures
The manifest uses `cargo-credential` universally and adds `security-framework` only for `target_os = "macos"`. It also carries an explicit MSRV line.

## Control Flow
Build-time flow is platform-conditional: macOS builds include Security Framework bindings, while other platforms still compile but expose an unsupported credential implementation.

## Dependencies
Depends on `cargo-credential`, and on macOS targets also `security-framework`.

## Integration Points
The conditional dependency setup mirrors the source's conditional export of a real provider versus `UnsupportedCredential`.

## Risks
Cross-platform consumers must understand that only macOS gets the real backend. MSRV and target-conditional dependency behavior are the main manifest concerns.

## Test/Build Signals
The target-specific dependency stanza and `rust-version = "1.95"` are the primary build signals.
