# Research: sources/cargo/crates/cargo-test-support/src/install.rs

## Purpose
Provides tiny assertion helpers for verifying whether `cargo install` produced or did not produce an executable in the expected install location.

## Important APIs/Data Structures
- `assert_has_installed_exe`
- `assert_has_not_installed_exe`
- Internal `check_has_installed_exe`
- `exe(name) -> String` to append the platform executable suffix

## Control Flow
- Public assertion helpers delegate to `check_has_installed_exe` and use `assert!` on the boolean result.
- `check_has_installed_exe` checks for `<path>/bin/<name><EXE_SUFFIX>`.
- `exe` centralizes suffix formatting for cross-platform expectations.

## Dependencies
- `std::env::consts::EXE_SUFFIX`
- `std::path::Path`

## Integration Points
- Works with install directories typically produced in the sandbox configured by the broader test-support crate.
- Intended for direct use in Cargo install-related integration tests.

## Risks
- Only checks file presence, not executability or correct binary contents.
- Assumes Cargo’s installed binary layout remains `bin/`.

## Test/Build Signals
- Provides a minimal, deterministic signal for install success/failure across platforms by abstracting the executable suffix.
