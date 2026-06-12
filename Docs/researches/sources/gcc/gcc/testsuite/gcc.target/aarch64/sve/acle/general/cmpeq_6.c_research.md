# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cmpeq_6.c

## Purpose
This AArch64 SVE code-generation test validates that `svand_z` lowers to the expected predicate or vector instruction sequence at `-O2`. The source wrappers are intentionally tiny so the testsuite can match exact backend output rather than higher-level behavior.

## Important APIs/Data Structures
Primary ACLE entry points are `svand_z`, `svptrue_b8`, `svcmpeq`, `svptrue_b16`, `svptrue_b32`, `svptrue_b64`. Key data shapes are `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`. Local test wrappers are `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`. Harness directives include `dg-do`, `dg-options`.

## Control Flow
The file defines several tiny wrappers that return the intrinsic result directly or after a simple predicate mask operation such as `svand_z`. The structured block comments above each wrapper describe the exact instruction pattern that the backend is expected to emit.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-O2`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
The test sits on the boundary between the Arm ACLE headers and the AArch64 backend instruction selector.. Expected lowering is framed around `test1`, `fcmeq`, `test2`, `test3`, `test4`, `test5`, and 2 more. The `check-function-bodies` harness couples the source wrappers to regex-matched assembly templates.

## Risks
Backend codegen tests are sensitive to instruction selection and to benign optimizer rewrites that still preserve semantics. Any alternate lowering that avoids test1, fcmeq, test2 will break the regex-based checks even if behavior stays correct.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. `dg-final { check-function-bodies }` validates regex-described assembly per wrapper. Function-body comments expect direct lowering through `test1`, `fcmeq`, `test2`, `test3`, `test4`, and 3 more.
