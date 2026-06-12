# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_conflict-1.c

## Purpose
Builds conflicting RVV mode requirements so the `vsetvl` pass must distinguish reusable settings from places where a new configuration is mandatory.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vbool1_t`, `vint8mf8_t`. Entry points under test: `f(int32_t * restrict in, int32_t * restrict out, size_t n, size_t cond, size_t cond2)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low.

## Control Flow
Defines 1 function(s): `f`. Uses 1 `if` condition(s) and 1 `else` arm(s) to create alternate basic blocks before or inside vector regions. Contains 1 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -fno-schedule-insns -fno-schedule-insns2`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization. Instruction scheduling is disabled to stabilize the conflict pattern seen by the `vsetvl` pass and assembler matcher.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. Its main integration role is ensuring the pass does not over-merge incompatible vector modes at control-flow joins. The file has 4 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work. Mask types (`vbool*`) encode LMUL indirectly, so misunderstandings there can cause subtle false positives or false negatives in expected mode counts.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -fno-schedule-insns -fno-schedule-insns2`. Assembler checks: expects `vsetvli` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au] .L[0-9]+\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au] j .L[0-9]+` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m8,\s*t[au],\s*m[au]` 1 time(s).
