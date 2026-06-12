# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/clamp_4.c

## Purpose
ACLE intrinsic coverage test that compiles calls around sve2p1, svminnm_x, svptrue_b8 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: sve2p1, svminnm_x, svptrue_b8, svmaxnm_x, svfloat16_t, svfloat32_t, svfloat64_t.
- Macros/template machinery: TEST.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Build flags: `-O`.
- Assembler signals checked: `fclamp z0\.h, z2\.h, z3\.h`; `fclamp z0\.s, z2\.s, z3\.s`; `fclamp z0\.d, z2\.d, z3\.d`; `movprfx z0, z1`.
