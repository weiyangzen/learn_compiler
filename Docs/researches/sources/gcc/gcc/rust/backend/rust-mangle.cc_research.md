# Research: sources/gcc/gcc/rust/backend/rust-mangle.cc

## Purpose
This file is the mangling-mode dispatcher. It centralizes the choice between legacy and v0 Rust symbol mangling and exposes the backend-facing `Mangler::mangle_item` implementation.

## Important APIs/data structures
- `Mangler::version`: static global mode flag initialized to `MangleVersion::LEGACY`.
- `Mangler::mangle_item(Context*, const TyTy::BaseType*, const Resolver::CanonicalPath&) const`: selects the concrete mangling algorithm.
- `MangleVersion` values are declared in the header and correspond to frontend option values.

## Control flow
Control flow is a single switch:
1. Read the static `version`.
2. Dispatch to `legacy_mangle_item` for `LEGACY`.
3. Dispatch to `v0_mangle_item` for `V0`.
4. Treat any other value as unreachable.

## Dependencies
- `rust-mangle.h` for the class/interface declaration.
- `rust-system.h` for `rust_unreachable`.
- Indirectly depends on both mangling backends declared in the header and linked from their implementation files.

## Integration points
- Called by backend codegen contexts that need a final assembler symbol for a Rust item.
- Consumes the process-global mangling mode set through `Mangler::set_mangling`, which is in turn tied to frontend option parsing (`rust/lang.opt` per the header comment).
- Shields the rest of the backend from needing to know whether legacy or v0 encoding is active.

## Risks
- The selected mangling mode is stored in a single static mutable variable, so correctness assumes one coherent compiler-wide policy and no concurrent conflicting use.
- Unknown integer values passed through `set_mangling` will cast directly into the enum and can fall into the `rust_unreachable` default path later.
- Because dispatch is centralized here, any mismatch between the selected mode and symbol expectations elsewhere becomes an ABI-wide issue rather than a local bug.

## Test/build signals
- This file has minimal internal logic; the primary validation is that option-driven mode changes route to the expected backend.
- Link-time errors would surface immediately if either `legacy_mangle_item` or `v0_mangle_item` definitions drift from the declared signature.
- Mode-selection regression tests should verify that identical items receive different prefixes (`_ZN` vs `_R`) when the configured mangling mode changes.
