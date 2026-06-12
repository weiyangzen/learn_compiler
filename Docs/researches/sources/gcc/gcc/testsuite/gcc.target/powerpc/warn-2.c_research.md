# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/warn-2.c

## Purpose
- This is a diagnostics contract test: success means the frontend/backend combination emits the expected warning text for a target-specific construct.

## Important APIs/Data Structures
- Primary callable surface in the file: `foo`.
- Defined functions/macros exposed to the test harness include `foo`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler-not "xsadddp" }`.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O -mdejagnu-cpu=power7 -mno-altivec"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Diagnostic wording drift can break the test even when the compiler still warns in the right conceptual place.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
- The critical build signal is diagnostic matching rather than successful execution or instruction shape.
