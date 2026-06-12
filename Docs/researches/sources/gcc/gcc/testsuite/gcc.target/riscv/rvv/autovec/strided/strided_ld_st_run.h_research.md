# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided/strided_ld_st_run.h

## Purpose
This header is the generic runtime harness for the strided subset. It converts the typed dataset macros supplied by the wrapper into a concrete `main` function that executes and validates the copy loop.

## Important APIs/Data Structures
It expects the wrapper to define `T`, `DATA`, `RUN_STRIDED_LD_ST`, and `N`. It then provides `main()` that iterates over the dataset cases and compares the sparse output locations against the expected plane.

## Control Flow
The outer loop walks every test case in `DATA`. For each case it reads the encoded stride, computes the logical element count as `N / stride`, runs the tested loop, and then checks every `stride`-th output slot, aborting on the first mismatch.

## Dependencies
It has no direct includes of its own and relies entirely on wrapper-provided macros and declarations. In practice those come from `strided_ld_st.h` and `strided_ld_st_data.h`.

## Integration Points
Every listed `strided_ld_st-run-1-*.c` file ends by including this header. That makes the header the single runtime checker shared across all scalar types in this subset.

## Risks
The checker samples only the strided positions it expects to be written, so it does not assert that non-strided positions remain untouched. That is appropriate for this suite but narrower than a full memory-diff oracle.

## Test/Build Signals
A successful run returns `0`; any wrong sparse copy result triggers `__builtin_abort()`. Because the harness is shared, one logic error here would affect every typed runtime test.
