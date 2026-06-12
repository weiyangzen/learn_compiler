# Research: sources/gcc/gcc/rust/checks/errors/borrowck/polonius/rust-polonius-ffi.h

## Purpose
- Defines the C++ side of the ABI shared with the Rust `ffi-polonius` crate.
- Encodes Polonius facts and result containers using plain-layout templates that bindgen can translate reliably.

## Important APIs/Data Structures
- Type aliases `Origin`, `Loan`, `Point`, `Variable`, and `Path` map Polonius dimensions to `size_t`.
- `FFI::Pair`, `FFI::Triple`, and `FFI::Slice` replace `std::pair` and `std::tuple` with bindgen-friendly layouts.
- `FFI::FactsView` is a frozen read-only view over all Polonius fact relations for a single function.
- `FFI::FFIVector<T>` wraps `std::vector<T>` and exposes `push`, `make_new`, `size`, and `at` for Rust interop.
- Aliases `FFIVectorPair` and `FFIVectorTriple` define the result shapes returned from Rust.
- Three overloaded `make_vector` helpers convert opaque FFI vector wrappers back into ordinary C++ vectors.
- `FFI::Output` holds the three result vector pointers returned from Rust.

## Control Flow
- This header is declarative, but its helper `make_vector` functions contain the key post-analysis conversion flow: iterate over opaque vectors, reconstruct C++ values, and return standard containers.
- `Slice` constructors freeze existing vector storage without copying, so callers prepare a `Facts` object elsewhere and then expose a view through `FactsView`.

## Dependencies
- Includes only `rust-system.h` by design so Rust bindgen can process it without full C++ front-end headers.
- Internally uses `std::vector` and `rust_assert`, which are expected to come from the included system layer.

## Integration Points
- Direct counterpart to Rust files `src/gccrs_ffi_generated.rs` and `src/gccrs_ffi.rs`.
- Used by `rust-polonius.h` to define the FFI contract for `polonius_run`.
- Result conversion helpers are what C++ callers use after Rust returns opaque vector pointers.

## Risks
- `FactsView` borrows underlying vector storage; any mutation or reallocation of the source `Facts` object after freezing invalidates the view.
- The ABI depends on template field order and exact `size_t` representation. Any deviation must be mirrored in regenerated Rust bindings.
- No ownership or destruction helpers are defined for returned heap-allocated `FFIVector` objects, so lifecycle management must be handled externally.

## Test/Build Signals
- The comment explicitly forbids extra C++ includes to preserve binding generation, which is a strong maintenance signal.
- Compile-time success across C++ and Rust is the main validation because this header sits directly on the FFI seam.
- `rust_assert` in `FFIVector::at` gives some debug-time bounds checking when decoding results back on the C++ side.
