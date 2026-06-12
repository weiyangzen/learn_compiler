# Research: sources/gcc/gcc/rust/util/rust-edition.h

## Purpose
This header exposes a lightweight edition enum and accessor for code that needs to know the active Rust edition without depending directly on the session manager.

## Important APIs/data structures
- `enum class Edition { E2015, E2018, E2021 };`
- `Edition get_rust_edition();`

## Control flow
- No runtime logic is present in the header.
- The top comment explicitly says the header exists to avoid including `rust-session-manager.h` in edition consumers.

## Dependencies
- No includes are needed in the header itself.

## Integration points
- Used by any utility or semantic code that wants edition information with minimal header fanout.
- Implemented in `rust-edition.cc`.

## Risks
- The enum must be kept synchronized with the session manager’s source-of-truth edition list.

## Test/build signals
- Header-only declarations; mismatches would show up as link errors or unreachable defaults in the implementation.
