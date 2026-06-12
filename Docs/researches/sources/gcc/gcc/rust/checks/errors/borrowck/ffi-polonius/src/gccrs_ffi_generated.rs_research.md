# Research: sources/gcc/gcc/rust/checks/errors/borrowck/ffi-polonius/src/gccrs_ffi_generated.rs

## Purpose
- Provides the raw Rust ABI declarations generated from the C++ FFI header `rust-polonius-ffi.h`.
- Defines the exact memory layout for fact payloads and result payloads exchanged between GCC C++ and the Rust Polonius engine wrapper.

## Important APIs/Data Structures
- Type aliases `Origin`, `Loan`, `Point`, `Variable`, and `Path` all map to `usize`, matching the C++ `size_t` contract.
- `Pair<T1, T2>`, `Triple<T1, T2, T3>`, and `Slice<T>` are `repr(C)` containers mirroring the C++ templates.
- `FactsView` is the core input struct. It contains slices for every Polonius fact relation, including `loan_issued_at`, `cfg_edge`, `subset_base`, `var_used_at`, `child_path`, and placeholder relations.
- `Output` carries three opaque result vectors: `loan_errors`, `move_errors`, and `subset_errors`.

## Control Flow
- This file is purely declarative. Runtime flow occurs when `src/lib.rs` reads a `FactsView` argument or returns an `Output` built around C++-allocated vectors.
- The data structure layout here determines how Rust interprets the C++ memory passed into `polonius_run`.

## Dependencies
- It is generated from the C++ declarations in `rust-polonius-ffi.h`.
- Uses `FFIVector`, whose opaque definition is provided in `gccrs_ffi.rs`.

## Integration Points
- `gccrs_ffi.rs` extends these generated types with conversions.
- `src/lib.rs` consumes `FactsView` and produces `Output`.
- `rust-polonius.h` and `rust-polonius.cc` must match this layout exactly for interop to work.

## Risks
- Generated bindings are brittle across even small C++ layout changes, especially if template field order, `size_t` assumptions, or packing behavior changes.
- Because there are no layout tests (`--no-layout-tests` in the documented bindgen command), breakage is more likely to surface only at runtime or integration time.
- All fact relations are represented as raw slices; ownership and lifetime discipline are entirely external.

## Test/Build Signals
- The concise generated surface indicates the FFI was intentionally restricted to plain C ABI-compatible structs.
- Build success depends on `gccrs_ffi.rs` being able to include this file and on downstream code finding all expected fields.
- Regeneration is expected when `rust-polonius-ffi.h` changes; lack of layout tests increases the need for integration validation.
