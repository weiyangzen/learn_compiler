# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/vec-avg-template.h
## Purpose
This header defines the scalar reference kernels for average-by-widening tests in the `autovec/widen` subset. It generates both floor-style average and rounded-up average variants across several signed and unsigned integer widths.

## Important APIs/Data Structures
The main APIs are the `TEST_TYPE` and `TEST_TYPE2` macros, which emit `vavg_TYPE` and `vavg2_TYPE` functions respectively. Each generated function widens its first operand to a larger intermediate type `TYPE2`, adds the second operand, then shifts right by one; `TEST_TYPE2` adds one before the shift to encode round-up behavior. `TEST_ALL()` expands these templates for `int8_t` through `uint32_t` source types with matching widened accumulator types up to `uint64_t`.

## Control Flow
Every emitted function is a simple `for` loop from `0` to `n`, writing one averaged result per element to `dst`. The widening cast on `a[i]` is the key control point because it establishes the non-overflowing intermediate width that the vectorizer should preserve in RVV lowering. The header ends by invoking `TEST_ALL()`, so any compilation unit that includes it gets the full family of average kernels immediately.

## Dependencies
Source-level dependencies are the included headers `<stdint-gcc.h>`. Its only direct include is `<stdint-gcc.h>`, and it deliberately avoids any project-local helper beyond the callers that include it.

## Integration Points
This header is used directly by `vec-avg-run.c` for runtime validation and by `vec-avg-rv32gcv.c` and `vec-avg-rv64gcv.c` for assembly-pattern checking. Because those compile-only tests include this header without additional wrappers, its function names and exact scalar expressions are the effective public interface for the mini test family.

## Risks
The `>> 1` formulation assumes arithmetic right shift behavior for signed types that matches the intended vector average semantics under the chosen test inputs. Any modification to the scalar expression could change rounding or overflow behavior and invalidate both runtime expectations and assembler scan counts in sibling tests. The header emits concrete functions on inclusion, so it must not be included in contexts that expect declarations only.

## Test/Build Signals
This header has no direct DejaGNU directives, but downstream runtime and compile-only tests treat its generated functions as the units under test. Passing signals therefore come from sibling files: successful execution for `vec-avg-run.c` and expected assembler matches for the RV32/RV64 compile variants.
