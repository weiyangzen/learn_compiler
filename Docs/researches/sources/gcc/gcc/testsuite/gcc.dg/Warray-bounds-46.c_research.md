# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-46.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/91631 - buffer overflow into an array member of a declared object not detected Test to verify that past-the-end accesses by string functions to member arrays by-reference objects are diagnosed.
- The file stresses subobject-boundary reasoning for string builtins operating on struct members, arrays of structs, and nested member selections.

## Important APIs/Data Structures
- Functions under test: strcpy_global, strcpy_global_array, strcpy_local, strcpy_ref, strcpy_ref_note, strncpy_vla_member.
- Data structures: struct MA17, struct MA3, struct VarLenStruct.
- Macros driving the scenario: SA, S36, S, T.
- Builtins referenced directly: __builtin_offsetof.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 6 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=52; bogus=2; message=2).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.
- String-call wrappers and macros are used to stop some builtin foldings and keep the warning attached to the intended subobject access path.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: char* strcpy (char*, const char*); char* strncpy (char*, const char*, size_t); struct MA17 gma; struct MA17 gma2[2].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Wno-unused-local-typedefs -Wno-stringop-overflow -ftrack-macro-expansion=0.
- Diagnostic expectations present: warning=52, bogus=2, message=2.
