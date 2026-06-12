# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/attributes_6.c

## Purpose
This attribute-focused compile test validates one narrow slice of the SVE ACLE feature-macro and fixed-length type contract. It is primarily a preprocessor or type-system probe rather than a runtime algorithm test.

## Important APIs/Data Structures
Primary ACLE entry points are `svld1`, `svst1`, `svand_z`. Key data shapes are `svint8_t`, `svbool_t`, `int8_t`. Local test wrappers are `test_add`, `test_add_gnu`, `test_load`, `test_store`, `test_and_z`. Harness directives include `dg-options`.

## Control Flow
The file defines several tiny wrappers that return the intrinsic result directly or after a simple predicate mask operation such as `svand_z`. The structured block comments above each wrapper describe the exact instruction pattern that the backend is expected to emit.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-O2 -msve-vector-bits=256`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
The test sits on the boundary between the Arm ACLE headers and the AArch64 backend instruction selector.. Expected lowering is framed around `test`, `add`, `ptrue`, `st1b`, `str`, `ld1b`, and 2 more. The `check-function-bodies` harness couples the source wrappers to regex-matched assembly templates.

## Risks
Backend codegen tests are sensitive to instruction selection and to benign optimizer rewrites that still preserve semantics. Any alternate lowering that avoids test, add, ptrue will break the regex-based checks even if behavior stays correct.

## Test/Build Signals
Options/feature flags are pinned explicitly by the file directives. `dg-final { check-function-bodies }` validates regex-described assembly per wrapper. Function-body comments expect direct lowering through `test`, `add`, `ptrue`, `st1b`, `str`, and 3 more.
