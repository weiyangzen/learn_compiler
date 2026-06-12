# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/tbl2_bf16.c

## Purpose
Exercises two-register table lookup intrinsics and checks that GCC emits one `tbl` instruction using the expected two-register table tuple and index vector. In this specific file, the tested element/type variant is `tbl2_bf16`.

## Important APIs/Data Structures
The main ACLE surface is `svtbl2`, `svtbl2_bf16`.
The source relies on `TEST_TBL2`, `TEST_TBL2_REV` to synthesize tiny helper functions with controlled register assignments and result locations.
Expected assembly is encoded as block comments consumed by `check-function-bodies`; those regex blocks are effectively the file's data structure for declaring the codegen contract.

## Control Flow
There is no algorithmic runtime path beyond the generated helpers. Each `TEST_*` invocation expands into a single function that calls one typed intrinsic and one overloaded alias, then the DejaGNU harness checks whether the compiled body matches the adjacent `tbl2` regex.
Within this file, the helpers span tied operand layouts, untied destination cases. That pattern is how the test stresses operand tying, constant materialization, predicate mode, or tuple-result behavior without introducing unrelated computation.

## Dependencies
- `test_sve_acle.h` for the shared `TEST_*` macro harness
- AArch64 SVE/SVE2 ACLE type names such as the `sv*` vectors and predicates referenced in the test invocations
- DejaGNU `dg-*` directives plus `check-function-bodies` for build-mode selection and assembly regex validation

## Integration Points
- The file contributes 3 codegen probes to the AArch64 GCC testsuite and focuses on the `tbl2` lowering path.
- It cross-checks typed ACLE entry points against overloaded aliases through `TEST_TBL2`, `TEST_TBL2_REV`.
- The emitted helper functions become inputs to `check-function-bodies`, which anchors backend regressions to concrete assembly spellings.

## Risks
- These tests are sensitive to register tuple formatting and destination aliasing, so harmless pretty-printing or operand-order shifts in the assembler output can invalidate the expected pattern.

## Test/Build Signals
- `check-function-bodies` is the primary oracle; it matches emitted assembly for `tbl2`-related helper functions rather than executing runtime behavior.
- The file is macro-driven through `TEST_TBL2`, `TEST_TBL2_REV`, so one source file expands into multiple tiny codegen probes.
- It covers 3 explicit test instantiations and 2 distinct ACLE intrinsic spellings.
