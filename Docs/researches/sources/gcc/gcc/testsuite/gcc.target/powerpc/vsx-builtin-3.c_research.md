# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-3.c

## Purpose
- This file is part of the PowerPC VSX builtin coverage set, typically wrapping one builtin family and binding it to explicit assembler or runtime expectations.
- Local test commentary indicates intent such as: `The __builtin_vsx_xvcmp[gt|ge|eq]dp and __builtin_vsx_xvcmp[gt|ge|eq]sp have been removed in favor of the overloaded vec_cmpeq, vec_cmpgt and vec_cmpge built-ins. The __builtin_vsx_xvcmp* builtins returned a vector result of the same type as the arguments. The vec_cmp* built-ins return a vector of boolenas of the same size as the arguments. Thus the result assignment must be to a boolean or cast to a boolean. Test both cases.`.

## Important APIs/Data Structures
- Uses Altivec/VSX vector types and overloaded intrinsics from `altivec.h`; these types are the main data model the test feeds into the backend.
- Direct builtin surface under test: `__builtin_vsx_xxpermdi_2df`, `__builtin_vsx_xxpermdi`, `__builtin_vsx_concat_2df`, `__builtin_vsx_xvrdpi`, `__builtin_vsx_xvrdpic`, `__builtin_vsx_xvrdpim`, `__builtin_vsx_xvrdpip`, `__builtin_vsx_xvrdpiz`, ....
- Defined functions/macros exposed to the test harness include `do_sel`, `do_perm`, `do_xxperm`, `do_concat`, `do_math`, `do_cmp`, `do_logical`, `do_xxsldwi`, `do_xvcvsxdsp`, `do_xvcvuxdsp`.
- Important vector data shapes mentioned directly in the file: `vector long`, `vector unsigned long`, `vector int`, `vector short`, `vector signed char`, `vector float`, `vector unsigned int`, `vector unsigned short`, `vector unsigned char`, `vector double`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler "xxsel" }`; `dg-final { scan-assembler "vperm" }`; `dg-final { scan-assembler "xvrdpi" }`; `dg-final { scan-assembler "xvrdpic" }`; `dg-final { scan-assembler "xvrdpim" }`; `dg-final { scan-assembler "xvrdpip" }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `altivec.h`.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mdejagnu-cpu=power7"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- Integrates directly with GCC PowerPC builtin lowering and vector type handling through `altivec.h` overload resolution.
- It integrates with GCC's VSX builtin declarations, overload resolution, and PowerPC instruction selector.
- The file directly composes with sibling test fixtures via `altivec.h`.
- Builtin expansion is the critical integration seam between the C front end, target hooks, and final machine description patterns.

## Risks
- A backend rename, builtin signature change, or different expansion path would break the test even if surrounding C syntax remains valid.

## Test/Build Signals
- Negative assembler scans matter here: the test is not only asking for correct output, but also forbidding less desirable instructions or helper calls.
- Final assembler scans act as the backend acceptance condition for the compile/assemble stage.
