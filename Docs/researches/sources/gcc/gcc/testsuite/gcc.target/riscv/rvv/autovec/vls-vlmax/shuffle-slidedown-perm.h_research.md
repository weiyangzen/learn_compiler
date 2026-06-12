# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slidedown-perm.h

## Purpose
This header is a permutation manifest for the vlmax slide-down shuffle tests. It does not define runtime code itself; instead, it enumerates the permutation tuples that the corresponding `.c` driver will instantiate.

## Important APIs/Data Structures
- Permutation macros such as `PERM4_1`, `PERM4_2`, `PERM4_3`, `PERM4_4`, `PERM4_5`, `PERM4_6`, `PERM8_1`, `PERM8_2`, `PERM8_3`, `PERM8_4` encode tuple parameters passed into the driver macros.
- Aggregation macros such as `DO_ALL_TEST4`, `DO_ALL_TEST8`, `DO_ALL_TEST16`, `DO_ALL_TEST32`, `DO_ALL_TEST64`, `DO_ALL_TEST128` group the permutation set by element count.
- The final `DO_ALL_TEST*` invocations trigger full instantiation once the driver has provided `TEST_*` and `PERMUTE*` definitions.

## Control Flow
The header first lists exhaustive 4-lane and 8-lane cases, then deliberately samples larger lane counts to avoid timeouts. At the end, it invokes the aggregated test macros so that inclusion of this header immediately materializes the full generated test matrix.

## Dependencies
- Includes "shuffle-slide.h".
- Assumes the includer has already defined the `TEST_*` and `PERMUTE*` family macros.
- Couples directly to the GCC testsuite preprocessor-based generation style.

## Integration Points
The paired driver file includes this header after defining the `MASK*` behavior. That makes this header the catalogue layer between generic shuffle support and the concrete RVV slide-down lowering checks.

## Risks
- Sampling for higher element counts leaves some permutations intentionally untested.
- Because it is header-only macro code, misuse or include-order mistakes surface as opaque preprocessor failures.
- The total generated surface is large enough that small catalogue edits can materially change backend instruction counts.

## Test/Build Signals
This header has no DejaGnu directives of its own. Its build signal is indirect: successful inclusion expands into the driver file tests, which then enforce assembler expectations.
