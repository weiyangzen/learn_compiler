# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-6.c

## Purpose
- This file is part of the PowerPC VSX builtin coverage set, typically wrapping one builtin family and binding it to explicit assembler or runtime expectations.
- Local test commentary indicates intent such as: `Check whether tdiv and tsqrt instructions generate the correct code.`; `Each of the *tdiv* and *tsqrt* instructions should be generated exactly 3 times (the two calls in the _1 function should be combined).`.

## Important APIs/Data Structures
- Direct builtin surface under test: `__builtin_vsx_xstdivdp_fe`, `__builtin_vsx_xstdivdp_fg`, `__builtin_vsx_xstsqrtdp_fe`, `__builtin_vsx_xstsqrtdp_fg`, `__builtin_vsx_xvtdivdp_fe`, `__builtin_vsx_xvtdivdp_fg`, `__builtin_vsx_xvtsqrtdp_fe`, `__builtin_vsx_xvtsqrtdp_fg`, ....
- Defined functions/macros exposed to the test harness include `test_div_df_1`, `test_sqrt_df_1`, `test_div_v2df_1`, `test_sqrt_v2df_1`, `test_div_v4sf_1`, `test_sqrt_v4sf_1`.
- Important vector data shapes mentioned directly in the file: `vector double`, `vector float`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler-times "xstdivdp" 3 }`; `dg-final { scan-assembler-times "xvtdivdp" 3 }`; `dg-final { scan-assembler-times "xvtdivsp" 3 }`; `dg-final { scan-assembler-times "xstsqrtdp" 3 }`; `dg-final { scan-assembler-times "xvtsqrtdp" 3 }`; `dg-final { scan-assembler-times "xvtsqrtsp" 3 }`.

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
- Instruction-count scans make the file sensitive to exact lowering choices, not just presence/absence of a capability.
