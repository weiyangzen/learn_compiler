# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/atomic-exchange-4.c

## Purpose
Test the atomic exchange expansion, execution. We're trying to generate this type of store/exchange/load sequence: st.global.u32 [g32], %r60; atom.global.exch.b32 %r22, [g32], 2; ld.global.u32 %r23, [g32]; with no insns inbetween. We compile this at -O0, to keep the compiler from optimizing out the "p = (P)" assignment. If the assignment is optimized out we don't test the generic case, iow we generate for instance atom.global.exch.b32 instead of atom.exch.b32. Compiling at -O0 however does introduce loads and stores in the store/exchange/load sequence, so we fix that by using the register keyword. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `memmodel`. File-scope state under observation: `unsigned int g32`; `unsigned long long int g64`. Macros/constants steering the scenario include `TEST`, `TEST2`, `TESTS`. Builtin or runtime touchpoints: `__atomic_store_n`, `__atomic_exchange_n`, `__atomic_load_n`, `__builtin_abort`. Attributes explicitly exercised include `shared`.

## Control Flow
`main` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Wno-long-long" }`. Atomic tests rely on the backend recognizing the requested memory model and address space without a user-level shim.

## Integration Points
The file plugs directly into the NVPTX backend path for atomic operation lowering.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-options "-Wno-long-long" }.
