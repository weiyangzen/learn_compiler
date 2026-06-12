# Research: sources/gcc/gcc/rust/checks/errors/borrowck/ffi-polonius/src/lib.rs

## Purpose
- Implements the Rust half of the GCC Rust borrow-check bridge to the Polonius engine.
- Converts GCC-produced fact tables into `polonius-engine` inputs, runs the analysis, optionally dumps intermediate state, and marshals borrow-check results back into C++-owned vector wrappers.

## Important APIs/Data Structures
- Declares `extern "C"` constructors and push helpers for `FFIVector`, `FFIVectorPair`, and `FFIVectorTriple`, all implemented on the C++ side.
- `GccrsAtom` is the unified atom type for all Polonius dimensions and implements the `polonius_engine::Atom` trait.
- `GccrsFacts` implements `FactTypes`, assigning `GccrsAtom` to `Origin`, `Loan`, `Point`, `Variable`, and `Path`.
- `impl From<gccrs_ffi::FactsView> for AllFacts<GccrsFacts>` converts each ABI slice into the full Polonius input relation set.
- `polonius_run` is the exported FFI entry point.

## Control Flow
- `polonius_run` receives a `FactsView` and `dump_enabled` flag, converts the input into `AllFacts<GccrsFacts>`, and invokes `Output::compute` with `Algorithm::DatafrogOpt`.
- When dumping is enabled, it prints sorted subsets, origin liveness, origin-loan contents, and all error sets with a custom decoded point format from `print_point`.
- It then allocates C++ vectors through the imported constructors and serializes:
- loan errors as pairs of point plus vector of loans,
- move errors as pairs of point plus vector of moved paths,
- subset errors as triples of point and two origins.
- Finally it returns an ABI `Output` pointing at those vectors.

## Dependencies
- Internal dependency on `gccrs_ffi` for all ABI types and conversions.
- External dependency on `polonius-engine::{AllFacts, Atom, FactTypes, Output}`.
- Relies on C++ implementations of all `FFIVector__*` functions declared in `rust-polonius.cc`.

## Integration Points
- Called from GCC C++ through the declaration in `rust-polonius.h`.
- Consumes fact layouts declared in `rust-polonius-ffi.h` and `gccrs_ffi_generated.rs`.
- Produces result containers that `rust-polonius-ffi.h` helper overloads convert back into standard C++ vectors.

## Risks
- The FFI is `unsafe` end to end: invalid input slices, allocation mismatches, or ownership leaks in the returned vectors are not guarded here.
- `Point` decoding assumes a 32-bit packed layout inside `usize`; callers must preserve that encoding contract.
- Dumping writes to stderr and sorts data for readability, which is useful for debugging but could be noisy or expensive for large fact sets.
- Memory ownership of returned `FFIVector` allocations is not documented here; leaks are possible unless the C++ side frees them elsewhere.

## Test/Build Signals
- The code compiles against a specific `polonius-engine` API shape, so dependency drift is caught at build time.
- Debug output is rich enough to serve as an integration signal when comparing GCC Rust facts against expected Polonius state.
- The explicit use of `Algorithm::DatafrogOpt` shows the intended analysis backend and would flag API incompatibility quickly if upstream changed.
