# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-sfminmax.c

## Purpose
- The file is a target-specific GCC testsuite case whose value comes from pinning one backend behavior to a small, reproducible C fragment.

## Important APIs/Data Structures
- Direct builtin surface under test: `__builtin_fminf`, `__builtin_fmaxf`.
- Defined functions/macros exposed to the test harness include `do_fmin`, `do_fmax`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler "xsmaxdp" }`; `dg-final { scan-assembler "xsmindp" }`.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mdejagnu-cpu=power7 -ffast-math"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.
- Builtin expansion is the critical integration seam between the C front end, target hooks, and final machine description patterns.

## Risks
- A backend rename, builtin signature change, or different expansion path would break the test even if surrounding C syntax remains valid.

## Test/Build Signals
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
