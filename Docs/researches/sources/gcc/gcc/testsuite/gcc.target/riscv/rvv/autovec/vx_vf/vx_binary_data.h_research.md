# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_binary_data.h

## Purpose
This header is the data reservoir for the `vx_vf` binary vector-scalar runtime tests. It packages lane-by-lane inputs and expected outputs for many operations so the tiny `*-run-*.c` drivers can instantiate a type- and operation-specific test without embedding their own literals.

## Important APIs/Data Structures
- `N` is fixed at `16`, so every test vector in this subset is sixteen lanes wide.
- `TEST_BINARY_DATA(T, NAME)` and `TEST_BINARY_DATA_WRAP(T, NAME)` synthesize the symbol names that the run files bind to `TEST_DATA`.
- Each dataset is shaped as `[][3][N]`: slot `0` holds the scalar `x` in element `0`, slot `1` holds the input vector, and slot `2` holds the expected result vector.
- The file contains signed and unsigned `8/16/32/64`-bit tables for many binary families, including arithmetic, bitwise, comparisons, `max`/`min`, saturating arithmetic, and average helpers such as `avg_floor` and `avg_ceil`.

## Control Flow
There is no runtime control flow here; the file is purely static data plus naming macros. The effective flow happens later when a run file selects one dataset through `TEST_BINARY_DATA_WRAP(T, NAME)` and the shared harness iterates across each record.

## Dependencies
The header does not include `<stdint.h>` itself, so it depends on the includer already making fixed-width integer typedefs such as `int16_t` and `uint64_t` visible. It also depends on consumers agreeing on `N` and on the `[scalar, input, expected]` tuple layout.

## Integration Points
Every listed binary run file includes this header, defines `TEST_DATA` as one of its generated symbols, and then includes `vx_binary_run.h` to execute the selected cases. The large operation catalog also makes this header a central maintenance point: adding or changing a binary test family requires the symbol names and tuple layout here to stay aligned with the macro contracts expected by the run harness.

## Risks
The file is macro- and literal-heavy, so small indexing mistakes can silently corrupt many tests. It encodes edge cases near signed minima/maxima and unsigned wraparound, which is valuable coverage but also means edits must preserve the intended overflow semantics exactly. Because the scalar value is stored in `TEST_DATA[i][0][0]`, any consumer that assumes the whole first row is meaningful would be wrong.

## Test/Build Signals
This header carries no DejaGnu directives and does not build on its own. Its strongest test signal is structural: the surrounding runtime harness expects the exact `[][3][N]` layout and aborts on the first mismatched lane when a run file selects one of these tables.
