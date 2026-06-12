# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m512h/asm-support.S

## Purpose
This assembly helper implements the low-level register snapshot mechanism for the `AVX512FP16 m512h` ABI tests. Its job is to capture the machine state immediately before or after an instrumented call so the C test harness can validate argument and return-value placement.

## Important APIs/Data Structures
The primary entry points are `snapshot`, `snapshot_ret`, alongside the common globals `callthis`, scalar register slots, vector register arrays, `x87_regs`, and `volatile_var`. The file also defines the storage layout in `.comm` directives, which must match the declarations in the companion `args.h`.

## Control Flow
`snapshot` saves general-purpose registers, copies the relevant vector registers into the global snapshot array, and then jumps indirectly through `callthis` so the target function executes with its incoming state preserved for later inspection. `snapshot_ret` saves the incoming first argument needed by some tests, calls through `callthis`, then records return registers and the x87 stack state before returning to the caller.

## Dependencies
This file depends on the symbol contract established by the sibling `args.h` header and on the assembler accepting the vector move instructions used for the chosen width. On ELF-like targets it also emits a `.note.GNU-stack` marker when applicable.

## Integration Points
Every ABI runtime test in this sub-suite reaches the target function through these helpers via `WRAP_CALL` or `WRAP_RET`. That makes the file the linchpin between high-level test code and actual hardware register state.

## Risks
The implementation is tightly coupled to calling-convention details, stack alignment, and the exact width of the vector register file. Any mismatch with the C declarations, or any change in the calling convention assumptions, can invalidate whole families of tests in ways that look like functional ABI regressions.

## Test/Build Signals
There are no DejaGnu scan directives here; successful assembly and correct interaction with the C harness are the signals. Internally, the most important build markers are the exported snapshot symbols and the vector-save operations such as `vmovdqu32 %zmm0, zmm_regs+0(%rip)`, `vmovdqu32 %zmm1, zmm_regs+64(%rip)`, `vmovdqu32 %zmm2, zmm_regs+128(%rip)`, `vmovdqu32 %zmm3, zmm_regs+192(%rip)`.
