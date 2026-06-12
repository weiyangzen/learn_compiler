# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvldrepl.c

## Purpose
This compile-only optimization test checks whether a simple LASX-vectorizable fused multiply-add style loop causes scalar coefficients `c[0]` and `c[1]` to be loaded through `xvldrepl.w`. The test expects two replicated-word loads, one for each loop-invariant scalar used across the vectorized loop body.

## Important APIs/Data Structures
- Global float arrays `a[N]`, `b[N]`, and `c[N]` with `N` defined as `258`.
- A single function `test()` containing the loop `a[i] = c[0] * b[i] + c[1];`.
- `dg-final` uses `scan-assembler-times "xvldrepl.w" 2` as the oracle.
- There are no explicit intrinsics in source; the test relies on optimization and backend lowering.

## Control Flow
- `test()` is one counted loop from `i = 0` to `i < 256`.
- Within the loop body, two loop-invariant coefficients are read from `c` and combined with one streaming load from `b`.
- The interesting control flow is not in the C source but in the optimizer: vectorization and invariant-hoisting should recognize that each scalar coefficient can be broadcast once per vector chunk using replicated loads.
- There is no runtime `main`; success is determined at compile time.

## Dependencies
- `dg-do compile` and `-O3 -mlasx`.
- GCC loop vectorization and invariant handling.
- LoongArch backend support for lowering scalar broadcasts to `xvldrepl.w`.
- DejaGnu assembler scanning.

## Integration Points
- Connects high-level scalar-array arithmetic with LoongArch-specific vector broadcast loads.
- Provides a targeted regression guard for the backend's interaction with vectorized memory access patterns.
- Complements the runtime `lasx-xvld.c` file by checking instruction selection rather than only load semantics.

## Risks
- The test only counts `xvldrepl.w` occurrences and does not confirm the complete loop schedule or whether the rest of the vectorized loop is optimal.
- It assumes a stable enough optimization pipeline that exactly two broadcasts are emitted; backend or vectorizer restructuring could change the count.
- Because there is no execution, it does not validate numerical behavior directly.

## Test/Build Signals
- Positive signal: the assembled output must contain `xvldrepl.w` exactly twice.
- `-O3` is essential; without vectorization and invariant optimization the expected replicated loads may not appear.
- Success is entirely compile-time and regex-based.
