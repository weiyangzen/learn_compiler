# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-3-run.c

## Purpose
This runtime companion checks that the mixed-order RVV argument cases in `abi-call-args-3.c` round-trip the correct mask or vector payload back to the caller.

## Important APIs/Data Structures
Important helpers are `INIT_DATA`, `check_mask`, `check_data`, and the `check_foo*` wrappers. The file uses `__riscv_vsetvlmax_e8m8`/`__riscv_vsetvlmax_e8mf8` to size packed mask and byte-vector test buffers.

## Control Flow
Each `check_foo*` routine builds golden and dummy buffers, casts them to the exact RVV types required by the target function, calls that function, and validates the returned-to-memory argument image. `main` drives the per-case checks and aborts on the first mismatch.

## Dependencies
The runtime depends on `abi-call-args-3.c`, `riscv_vector.h`, and standard C utilities for memory initialization, printing, and abort-based failure.

## Integration Points
This is the semantic counterpart to the compile-only register-placement test: it ensures the backend’s chosen placement still preserves the intended value when real data crosses the call edge.

## Risks
The main risks are cross-talk between adjacent grouped registers, incorrect packed-mask lane counts, and stack reload bugs when later vector arguments spill out of the primary calling-register window.

## Test/Build Signals
options: "-O1"  extra directives: abi-call-args-3.c 
