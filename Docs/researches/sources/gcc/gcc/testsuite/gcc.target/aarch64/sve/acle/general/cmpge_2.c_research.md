# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/cmpge_2.c

## Purpose
This AArch64 SVE code-generation test validates that `svcmpge` lowers to the expected predicate or vector instruction sequence at `-O2`. The source wrappers are intentionally tiny so the testsuite can match exact backend output rather than higher-level behavior.

## Important APIs/Data Structures
Primary ACLE entry points are `svcmpge`, `svptest_any`, `svptrue_b16`, `svptrue_b32`, `svptrue_b64`. Key data shapes are `svbool_t`, `svuint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`. Local test wrappers are `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, and 8 more. Harness directives include `dg-do`, `dg-options`.

## Control Flow
Each function is a small wrapper that computes a predicate or vector result and either returns it or feeds it into `svptest_any`. There are no branches or loops; the interesting control-flow signal is whether the compiler selects the expected instruction sequence without extra tests or temporaries.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-O2`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
The test sits on the boundary between the Arm ACLE headers and the AArch64 backend instruction selector.. Several wrappers deliberately consume predicate results through `svptest_any` to check whether GCC can avoid or keep explicit `ptest` instructions as appropriate.

## Risks
Backend codegen tests are sensitive to instruction selection and to benign optimizer rewrites that still preserve semantics. Predicate-consumption patterns are particularly sensitive because the backend may legitimately insert or remove `ptest` depending on dataflow.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Additional final checks look for `cmphs`, `cmphs  , #10`, `ptest`.
