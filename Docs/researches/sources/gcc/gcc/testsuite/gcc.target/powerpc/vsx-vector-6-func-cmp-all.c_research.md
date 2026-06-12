# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-vector-6-func-cmp-all.c

## Purpose
- Primary test mode is `compile { target lp64 }` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- This file belongs to the split VSX builtin validation harness where one file checks exact instruction selection and a paired runnable file checks semantic correctness.
- Local test commentary indicates intent such as: `This file just generates calls to the various builtins and verifies the expected number of instructions for each builtin were generated.`.

## Important APIs/Data Structures
- The important “API” is the DejaGnu directive set plus the source fragment itself; there may be little or no reusable callable surface beyond one synthetic test function.

## Control Flow
- There is no meaningful runtime control flow; the compiler pass pipeline and final DejaGnu checks are the effective control flow for this test.
- At the harness level the flow is driven by directives: `dg-do compile { target lp64 }`; `dg-final { scan-assembler-times {\mxvcmpeqsp\M} 6 }`; `dg-final { scan-assembler-times {\mxvcmpgtsp\M} 4 }`; `dg-final { scan-assembler-times {\mxvcmpgesp\M} 4 }`; `dg-final { scan-assembler-times {\mxvcmpeqdp\M} 6 }`; `dg-final { scan-assembler-times {\mxvcmpgedp\M} 4 }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `vsx-vector-6-func-cmp-all.h`.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mvsx"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- It is coupled to the sibling header/source pair for the same operator family, and the reports for those files should be read together to understand the whole test contract.
- The file directly composes with sibling test fixtures via `vsx-vector-6-func-cmp-all.h`.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Instruction-count scans make the file sensitive to exact lowering choices, not just presence/absence of a capability.
