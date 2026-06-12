# Research: sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_4.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_4.h` is a shared i386 testsuite header that centralizes l fma 4 helpers, macros, or runtime gating for sibling test files.

## Important APIs/Data Structures
- Defined functions: `test_noneg_add_noneg_add, test_noneg_add_noneg_sub, test_noneg_add_neg_add, test_noneg_add_neg_sub, test_noneg_sub_noneg_add, test_noneg_sub_noneg_sub, test_noneg_sub_neg_add, test_noneg_sub_neg_sub, test_neg_add_noneg_add, test_neg_add_noneg_sub, and 6 more`.
- Preprocessor macros: `l_fma_4`.
- File-scope state or operands under test: `i`.
- GCC attributes that shape semantics: `sseregparm`.

## Control Flow
This header contributes control flow indirectly. Companion tests include it, then route execution or assembler matching through the helpers and macros it defines.

## Dependencies
The file depends mainly on the i386/x86_64 backend, the DejaGnu harness, and the target feature set selected by command-line options or board configuration.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
