# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-vector-3.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file checks VSX vector intrinsic lowering or semantics outside the split helper harness, usually for a compact set of wrapper functions or a single runtime scenario.

## Important APIs/Data Structures
- Primary callable surface in the file: `vector_add`, `vector_subtract`, `vector_multiply`, `vector_multiply_add`, `vector_multiply_subtract`, `vector_divide`.
- Defined functions/macros exposed to the test harness include `vector_add`, `vector_subtract`, `vector_multiply`, `vector_multiply_add`, `vector_multiply_subtract`, `vector_divide`.
- Important vector data shapes mentioned directly in the file: `vector double`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler "xvadddp" }`; `dg-final { scan-assembler "xvsubdp" }`; `dg-final { scan-assembler "xvmuldp" }`; `dg-final { scan-assembler "xvdivdp" }`; `dg-final { scan-assembler "xvmadd" }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O2 -ftree-vectorize -mdejagnu-cpu=power7"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
