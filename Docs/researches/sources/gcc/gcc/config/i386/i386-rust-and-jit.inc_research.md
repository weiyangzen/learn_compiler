# Research: sources/gcc/gcc/config/i386/i386-rust-and-jit.inc

## Purpose
This include fragment centralizes the export of x86 architecture and feature names for consumers that need a language-frontend-style target capability list. In this subset it is used by the Rust frontend, and the filename indicates it is also intended to be shareable with JIT-related code.

## Important APIs/data structures
- The file is macro-driven and expects `ADD_TARGET_INFO(key, value)` to be defined by the includer.
- It emits one `target_arch` pair:
  `"x86_64"` when `TARGET_64BIT` is set, otherwise `"x86"`.
- It emits many `target_feature` strings gated by backend feature macros such as `TARGET_SSE`, `TARGET_AVX2`, `TARGET_BMI`, `TARGET_VPCLMULQDQ`, and others.
- Some features intentionally emit aliases:
  `bmi1` and `bmi` for `TARGET_BMI`, `rdrand` and `rdrnd` for `TARGET_RDRND`, and `pclmulqdq` plus `vpclmulqdq` for `TARGET_VPCLMULQDQ`.

## Control flow
- Control flow is a straight-line sequence of `if (TARGET_...) ADD_TARGET_INFO(...)` checks.
- The includer supplies the side effect for each emitted pair; this fragment only decides which architecture/features are exposed.
- Because inclusion happens inside a function body in `i386-rust.cc`, the fragment is compiled as executable code rather than as a preprocessed data table.

## Dependencies
- Relies on x86 target feature macros such as `TARGET_SSE4_2`, `TARGET_AVX512F`, `TARGET_POPCNT`, and `TARGET_MOVBE` being in scope.
- Requires an `ADD_TARGET_INFO` macro with the signature used by Rust/JIT target metadata collectors.
- Depends indirectly on the option-resolution work done earlier in the backend so the `TARGET_...` predicates already reflect the effective target state.

## Integration points
- Included by `i386-rust.cc` with `ADD_TARGET_INFO` bound to `rust_add_target_info`.
- The shared-fragment design suggests other frontends or JIT integration points can include the same file with a different collector macro to keep target feature naming aligned.
- The feature strings mirror Rust-facing naming rather than raw GCC option spellings, which makes this file a compatibility bridge between GCC x86 target state and frontend target-feature ecosystems.

## Risks
- Feature coverage is manual. New x86 ISA bits added in option code can be forgotten here, causing Rust/JIT consumers to under-report available capabilities.
- Alias spellings are part of external compatibility behavior; changing or removing one could break frontend expectations.
- Because this is executable include code, includers must define `ADD_TARGET_INFO` correctly and include it in a valid context.

## Test/build signals
- Build success depends on includers defining `ADD_TARGET_INFO` and the referenced `TARGET_...` macros.
- Frontend tests that inspect emitted Rust target features or conditional compilation behavior provide the main runtime validation.
- The comment "features officially stabilised in rustc" signals that the emitted list is intentionally curated rather than exhaustive, so compatibility tests against Rust expectations are important.
