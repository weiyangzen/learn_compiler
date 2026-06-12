# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_3.c

## Purpose
This file validates call-site diagnostics when an ordinary function with no SME state attempts to call ZA-sharing callees or callbacks. It ensures GCC rejects both direct and indirect calls that would require `za` or preserved-SME state to exist when the caller has none.

## Important APIs/Data Structures
- The state-qualified callee types under test are `[[arm::in("za")]], [[arm::out("za")]], [[arm::inout("za")]], [[arm::preserves("za")]]`.
- The central data structure is `struct callbacks`, which embeds function pointers carrying each ZA state flavor.
- The file encodes `8` expected call-site diagnostics in a single caller function.

## Control Flow
`normal_caller` performs the whole matrix: it calls a normal callee, then direct `in`/`out`/`inout`/`preserves` callees, then repeats the same pattern through function pointers stored in `struct callbacks`. The function body itself is unimportant at runtime; each marked call site is a separate diagnostic check.

## Dependencies
- No headers or helper macros are required.
- DejaGnu line-anchored `dg-error` comments are the primary harness dependency.

## Integration Points
This test hits GCC's call compatibility checks after type formation. It is the bridge between attribute parsing and code generation, proving that illegal state transitions are rejected before the backend ever sees them.

## Risks
Coverage is limited to a caller with no SME state, so it does not model more subtle transitions between compatible annotated callers. Diagnostic wording changes can also require updates even when the semantic rule stays the same.

## Test/Build Signals
- Diagnostic expectations: 8 errors, 0 warnings, 0 messages, 0 `dg-bogus` guards, and 0 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.
