# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx-builtin-7.c

## Purpose
- This file is part of the PowerPC VSX builtin coverage set, typically wrapping one builtin family and binding it to explicit assembler or runtime expectations.
- Local test commentary indicates intent such as: `PR testsuite/119382 Note: Added -fno-ipa-icf to disable Interprocedural Identical Code Folding (ICF). Without this, insert_di_0_v2 is merged with insert_di_0 due to improved alias analysis introduced in commit r15-7961-gdc47161c1f32c3. This results in the compiler replacing insert_di_0_v2 with a tail call to insert_di_0, altering expected test behavior. Disabling ICF ensures correct execution of the test.`; `Test simple extract/insert/slat operations. Make sure all types are supported with various options.`.

## Important APIs/Data Structures
- Uses Altivec/VSX vector types and overloaded intrinsics from `altivec.h`; these types are the main data model the test feeds into the backend.
- Defined functions/macros exposed to the test harness include `extract_df_0_reg`, `extract_df_1_reg`, `extract_df_n_reg`, `extract_df_0_mem`, `extract_df_1_mem`, `extract_df_n_mem`, `insert_df_0`, `insert_df_1`, `insert_df_n`, `splat_df_reg`, `splat_df_mem`, `extract_di_0_reg`, ....
- Important vector data shapes mentioned directly in the file: `vector double`, `vector float`, `vector int`, `vector unsigned int`, `vector short`, `vector unsigned short`, `vector signed char`, `vector unsigned char`, `vector signed short`, `vector signed int`, ....

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.
- At the harness level the flow is driven by directives: `dg-final { scan-assembler-times {\mrldic\M} 0  { target { be && ilp32 } } }`; `dg-final { scan-assembler-times {\mrldic\M} 65 { target { be && lp64 } } }`; `dg-final { scan-assembler-times {\mrldic\M} 65 { target le } }`; `dg-final { scan-assembler-times "xxpermdi" 33 { target be } }`; `dg-final { scan-assembler-times "xxpermdi" 35 { target le } }`; `dg-final { scan-assembler-times "vspltisb" 2 }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `altivec.h`.
- Compilation options are part of the dependency surface: `dg-options "-O2 -mdejagnu-cpu=power7 -fno-inline-functions -fno-ipa-icf"`.
- Target gating depends on directives such as `dg-require-effective-target powerpc_vsx`.

## Integration Points
- Integrates directly with GCC PowerPC builtin lowering and vector type handling through `altivec.h` overload resolution.
- It integrates with GCC's VSX builtin declarations, overload resolution, and PowerPC instruction selector.
- The file directly composes with sibling test fixtures via `altivec.h`.

## Risks
- Because the case is small and target-specific, it can be brittle to backend refactoring that changes exact diagnostics, instruction counts, or dump text without changing user-visible semantics.

## Test/Build Signals
- Instruction-count scans make the file sensitive to exact lowering choices, not just presence/absence of a capability.
