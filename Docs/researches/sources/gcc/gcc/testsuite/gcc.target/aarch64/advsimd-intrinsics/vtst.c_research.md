# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vtst.c

## Purpose
This AdvSIMD test validates `vtst`/`vtstq`, the pairwise bitwise-test intrinsics that return all-ones lanes when the two operands share a common set bit. It is unusual in this directory because it checks the same operation over signed, unsigned, and polynomial interpretations of the same lane widths.

## Important APIs/Data Structures
The file defines `INSN_NAME vtst`, `TEST_MSG`, custom `TEST_BINARY_OP` wrappers, and expected result vectors consumed by the local `main`. The important types come from `<arm_neon.h>` and the result formatting/check helpers come from the local harness headers. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`. Locally visible functions: `FNNAME`; `FNNAME1`; `main`. Key macros: `INSN_NAME`; `TEST_MSG`; `FNNAME1`; `FNNAME`; `TEST_BINARY_OP1`; `TEST_BINARY_OP`; `TEST_MACRO_NO64BIT_VARIANT_1_5`; `CMT`.

## Control Flow
The source provides its own `main`, which invokes generated execution functions over multiple type families. The custom test macros load two vectors, invoke `vtst`/`vtstq`, store the results, and compare them against the signed, unsigned, and polynomial expectations defined in this file.

## Dependencies
Dependencies are `<arm_neon.h>`, `arm-neon-ref.h`, and `compute-ref-data.h`. The file does not include a template harness; instead it redefines the binary-op macros locally to fit the `vtst` semantics. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`.

## Integration Points
It integrates at the boundary between the generic AdvSIMD test harness and a non-arithmetic intrinsic whose logical semantics differ from plain add/sub/mul templates. That makes it a useful regression for type-driven intrinsic overloading and result materialization.

## Risks
The custom local macros mean this test can drift from the conventions used by the template-based files. Because the same bit patterns are interpreted through several type systems, a mistaken expectation can look like a compiler bug.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
