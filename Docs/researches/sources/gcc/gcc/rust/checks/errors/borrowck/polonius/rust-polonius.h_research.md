# Research: sources/gcc/gcc/rust/checks/errors/borrowck/polonius/rust-polonius.h

## Purpose
- Defines the higher-level C++ representation of Polonius inputs and utilities around the Rust FFI contract.
- Bridges GCC Rust fact collection and debugging output to the Rust `polonius_run` entry point.

## Important APIs/Data Structures
- `FullPoint` decodes compressed `Point` values into basic-block index, statement index, and start/mid position, and defines stream formatting.
- `Facts` owns the full set of Polonius fact relations as `std::vector` fields matching the required relations.
- `Facts::freeze()` creates an `FFI::FactsView` borrowing the current vectors for FFI transmission.
- Numerous `dump_*` methods print each relation in a Polonius-friendly textual form.
- Declares `extern "C" FFI::Output polonius_run(FFI::FactsView, bool)` and the `FFIVector__*` helper functions used by Rust.

## Control Flow
- Callers populate a `Facts` instance incrementally.
- `freeze()` constructs a borrowed ABI view over the current vectors without copying.
- C++ code then calls `polonius_run`, passing the frozen view and optional dump flag.
- If needed, helper dump methods can emit the same facts before or after analysis for debugging or differential comparison.

## Dependencies
- Includes `<ostream>` and `rust-polonius-ffi.h`.
- Relies on `std::vector`, `std::pair`, and GCC/Rust system headers pulled in transitively by the FFI header.

## Integration Points
- Upstream fact collectors in the borrow-checker populate `Facts`.
- The Rust FFI crate consumes `FactsView` with the exact field ordering declared here.
- Result pointers returned from Rust are interpreted through the same FFI layer and can be converted back with `make_vector`.

## Risks
- `freeze()` is efficient but unsafe if the owning `Facts` vectors are mutated or reallocated before Rust finishes reading them.
- `FullPoint` decoding and the Rust-side `print_point` logic must stay consistent; a divergence would confuse diagnostics and dumps.
- The header comment notes that output propagation is "not yet implemented" beyond dumping and raw return structs, which suggests surrounding integration may still be evolving.

## Test/Build Signals
- The many relation-specific dump methods are strong debugging aids and implicitly document expected fact shapes.
- Compile-time integration with both C++ callers and Rust bindgen consumers is a major signal that the ABI remains synchronized.
- The class is header-only for most behavior, so ODR and include hygiene matter during compiler builds.
