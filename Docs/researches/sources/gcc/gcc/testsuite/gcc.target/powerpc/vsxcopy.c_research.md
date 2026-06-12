# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsxcopy.c

## Purpose
- Primary test mode is `compile` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file checks VSX copy or move behavior, making sure simple source-level vector motion does not regress into an unexpected instruction sequence.

## Important APIs/Data Structures
- Primary callable surface in the file: `fun`.
- Defined functions/macros exposed to the test harness include `fun`.
- Attributes such as `__attribute__ ((vector_size (16))` are part of the contract because they pin optimization or inlining behavior for the backend.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-do compile`; `dg-final { scan-assembler {\m(lxvd2x|lxv)\M} }`; `dg-final { scan-assembler {\m(stxvd2x|stxv)\M} }`; `dg-final { scan-assembler-not "xxpermdi" }`.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O1 -mvsx"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
