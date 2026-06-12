# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_back_prop-38.c

## Purpose
Exercises the RVV `vsetvl` back-propagation logic so a later or dominating VLMax configuration can be reused across adjacent vector regions instead of re-emitting redundant setup instructions.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vfloat32mf2_t`, `vint16mf4_t`, `vint32mf2_t`, `vint8mf8_t`, `vuint32mf2_t`. Entry points under test: `f(int32_t * restrict in, int32_t * restrict out, int32_t * restrict in2, int32_t * restrict out2,  int n, int cond, int cond2)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low. Some vector temporaries are intentionally left uninitialized before a store; this is acceptable here because the test only cares about generated assembler structure, not runtime behavior.

## Control Flow
Defines 1 function(s): `f`. Uses 2 `if` condition(s) and 2 `else` arm(s) to create alternate basic blocks before or inside vector regions. Contains 10 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. Its integration role is checking backward propagation of a usable VLMax state from later vector uses toward earlier program points. The file has 4 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Uninitialized vector locals make the source unsuitable as a runtime test; it is safe only because DejaGnu uses it as compile-only backend coverage. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. Assembler checks: expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]` 2 time(s); expects `vsetvli reg,\s*zero,\s*e16,\s*mf4,\s*t[au],\s*m[au]` 1 time(s); expects `vsetvli zero,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]` 1 time(s); expects `vsetvli` 4 time(s).
