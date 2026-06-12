# Research: sources/cargo/src/cargo/util/once.rs

## Purpose
This module polyfills missing convenience behavior on stable `std::sync::OnceLock` and `std::cell::OnceCell`.

## Important APIs/Data Structures
- `trait OnceExt` defines `try_borrow_with`, `try_borrow_mut_with`, `replace`, and `filled`.
- There are implementations for both `std::sync::OnceLock<T>` and `std::cell::OnceCell<T>`.

## Control Flow
- `try_borrow_with` returns an existing value if initialized, otherwise evaluates the closure, tries to `set` it, and returns whichever value ended up stored.
- `try_borrow_mut_with` does the same for mutable access, temporarily taking the cell value if one exists.
- `replace` swaps in a new value if initialized or initializes the cell otherwise.
- `filled` is a simple presence check.

## Dependencies
- Uses only the standard library.

## Integration Points
- Re-exported from `util/mod.rs`.
- Useful anywhere Cargo wants `get_or_try_init`-like behavior on stable Rust.

## Risks
- The docs explicitly note these polyfills are not equivalent to unstable `get_or_try_init`; concurrent initializers may run the closure multiple times.
- Closures therefore must tolerate duplicate evaluation.

## Test/Build Signals
This file has no local tests. The main correctness signal is the explicit documentation of weaker semantics than the unstable standard-library APIs.
