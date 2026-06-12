# Research: sources/gcc/gcc/testsuite/c-c++-common/initpri1.c

## Purpose
This initialization-priority regression file contributes to the `init_priority` test cluster for `initpri1.c`, either by aggregating helper translation units or by defining one constructor/destructor participant whose ordering is validated at runtime.

## Important APIs/Data Structures
- The file is intentionally minimal; its main “API” surface is the testsuite directive block and the exact source syntax GCC is expected to accept or reject.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Direct includes: `"initpri1_part_c1.c"`, `"initpri1_part_c2.c"`, `"initpri1_part_c3.c"`, `"initpri1_part_d1.c"`, `"initpri1_part_d2.c"`, `"initpri1_part_d3.c"`, `"initpri1_part_cd4.c"`, `"initpri1_part_main.c"`.
- Compilation flags pinned by the test: `-DCDTOR_LINKAGE=`.
- Initialization-priority tests also depend on constructor/destructor ordering support and, in split variants, on companion translation units included or linked as part of the scenario.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Quoted includes tie this file to adjacent fixture headers or translation-unit fragments, so directory layout and include order are part of the test contract.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `run { target init_priority`.
- Pinned build flags: `-DCDTOR_LINKAGE=`.
