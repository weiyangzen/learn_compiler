# Research: sources/gcc/gcc/rust/checks/errors/borrowck/ffi-polonius/src/gccrs_ffi.rs

## Purpose
- Wraps bindgen-generated FFI types with hand-written Rust conveniences for the GCC Rust to Polonius bridge.
- Defines safe-ish conversion glue from raw C ABI slices and tuple structs into Rust collections and `GccrsAtom` tuples used by `src/lib.rs`.

## Important APIs/Data Structures
- `include!("gccrs_ffi_generated.rs");` imports the raw ABI declarations generated from `rust-polonius-ffi.h`.
- `FFIVector` is declared as an opaque `repr(C)` type using `PhantomData` and `PhantomPinned`, following the Rust Nomicon opaque FFI pattern.
- `impl Into<(GccrsAtom, GccrsAtom)> for Pair<...>` and the triple variant convert C++ pair/triple records into Rust tuples.
- `impl<OUT, IN> Into<Vec<OUT>> for Slice<IN>` is the main bridge for turning `Slice<T>` raw pointer/length pairs into owned Rust vectors.

## Control Flow
- There is no top-level runtime flow; callers in `lib.rs` invoke these conversions while constructing `AllFacts<GccrsFacts>`.
- `Slice::into()` performs the critical data movement: it uses `from_raw_parts`, iterates over copied elements, converts each item, and collects them into a `Vec`.

## Dependencies
- Depends on the generated ABI declarations in `gccrs_ffi_generated.rs`.
- Uses `std::marker::{PhantomData, PhantomPinned}` and `std::slice::from_raw_parts`.
- Depends conceptually on `GccrsAtom` from `src/lib.rs`, which is imported with `use crate::GccrsAtom`.

## Integration Points
- `src/lib.rs` relies on these `Into` impls to populate Polonius `AllFacts`.
- The file is the Rust counterpart to `rust-polonius-ffi.h`; both sides must agree on layout for `Pair`, `Triple`, `Slice`, `FactsView`, and `Output`.

## Risks
- `Slice::into()` dereferences raw pointers under `unsafe`; lifetime or allocation mismatches on the C++ side would become undefined behavior here.
- The generic `Into` impls assume element types are `Copy` and convertible into the expected Rust atom type. ABI drift would likely compile but misinterpret data.
- The generated include is intentionally post-processed manually, so regeneration requires preserving these custom wrappers.

## Test/Build Signals
- Successful compilation proves the generated bindings and manual wrappers still align.
- The file comments document the exact `bindgen` invocation, which is a strong build signal for regeneration workflow.
- Runtime validation depends on correct round-tripping through `polonius_run`; there are no self-tests in this file.
