# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-extract-6.c

## Purpose
- The file isolates a narrow vector element extraction/insertion or scalar load/store conversion path so the backend can be checked against a specific instruction shape.

## Important APIs/Data Structures
- Primary callable surface in the file: `test_vpasted`.
- Defined functions/macros exposed to the test harness include `test_vpasted`.
- Important vector data shapes mentioned directly in the file: `vector unsigned long`.

## Control Flow
- Control flow is usually a single straight-line wrapper function; the test outcome comes from final assembler expectations rather than complex runtime branching.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler-times {\mxxpermdi\M} 1    }`; `dg-final { scan-assembler-not   {\mvspltisw\M}      }`; `dg-final { scan-assembler-not   {\mxxlor\M}         }`; `dg-final { scan-assembler-not   {\mxxlxor\M}        }`; `dg-final { scan-assembler-not   {\mxxspltib\M}      }`; `dg-final { scan-assembler-not   {\mlxvx?\M}         }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mvsx"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- The file plugs into the GCC testsuite harness, where `dg-*` directives define compile/run mode, target gating, and the post-build assertions to evaluate.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Instruction-count scans make the file sensitive to exact lowering choices, not just presence/absence of a capability.
