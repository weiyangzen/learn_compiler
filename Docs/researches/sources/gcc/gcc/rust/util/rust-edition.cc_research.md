# Research: sources/gcc/gcc/rust/util/rust-edition.cc

## Purpose
This file provides a narrow adapter from the session manager’s compile-option edition enum to a lightweight utility-layer `Rust::Edition` enum.

## Important APIs/data structures
- `Edition get_rust_edition()`.
- It switches over `Session::get_instance().options.get_edition()` and returns `Edition::E2015`, `E2018`, or `E2021`.

## Control flow
- The function is a direct `switch` over the session’s configured edition.
- Unknown cases fall into `rust_unreachable()`, so the adapter assumes the session option set and the utility enum remain in sync.

## Dependencies
- Includes `rust-edition.h` and `rust-session-manager.h`.
- Depends on `Session`, `CompileOptions::Edition`, and the global session singleton.

## Integration points
- Allows code that only needs the selected Rust edition to avoid including the heavier session-manager interface directly.
- Any parser, resolver, or semantic feature gate code can use this utility-level accessor.

## Risks
- The utility enum currently stops at `E2021`; if a new edition is added to compile options before this adapter is updated, the default path becomes reachable.

## Test/build signals
- No selftests appear here.
- Compile-time exhaustiveness is partial because the `switch` uses a default `rust_unreachable()` instead of omitting `default`; runtime coverage from edition-sensitive tests is important.
