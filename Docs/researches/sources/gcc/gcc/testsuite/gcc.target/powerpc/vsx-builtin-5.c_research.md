# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-5.c

## Purpose
- This file is part of the PowerPC VSX builtin coverage set, typically wrapping one builtin family and binding it to explicit assembler or runtime expectations.
- Local test commentary indicates intent such as: `Make sure double extract doesn't use a store instruction.`.

## Important APIs/Data Structures
- Direct builtin surface under test: `__builtin_vec_extract`, `__builtin_vec_ext_v2df`.
- Defined functions/macros exposed to the test harness include `d0`, `d1`, `e0`, `e1`.
- Important vector data shapes mentioned directly in the file: `vector double`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler "xxpermdi" }`; `dg-final { scan-assembler-not "stxvd2x" }`.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mdejagnu-cpu=power7"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- It integrates with GCC's VSX builtin declarations, overload resolution, and PowerPC instruction selector.
- Builtin expansion is the critical integration seam between the C front end, target hooks, and final machine description patterns.

## Risks
- A backend rename, builtin signature change, or different expansion path would break the test even if surrounding C syntax remains valid.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
