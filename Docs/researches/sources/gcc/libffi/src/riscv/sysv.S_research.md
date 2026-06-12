# Research: sources/gcc/libffi/src/riscv/sysv.S

## Purpose
This assembly file provides the RISC-V call and closure stubs that move data between libffi's `call_context` layout and the architecture's real argument/return registers.

## Important APIs/data structures
- Entry points:
  - `ffi_call_asm`
  - `ffi_closure_asm`
  - `ffi_go_closure_asm`
- Shared frame constant: `FRAME_LEN`.
- Shared structure contract: `call_context` as documented in the file comments.

## Control flow
`ffi_call_asm` does not build a conventional frame on top of the current stack. Instead it saves `fp` and `ra` into the trailing save slots inside the caller-provided `call_context`, then switches `sp` to the caller-allocated stacked-argument area so the eventual foreign callee sees exactly the desired overflow stack. It reloads `fa0`-`fa7` and `a0`-`a7` from `call_context`, performs `jalr` through the function pointer, and stores the register return values back into the first FP/int slots of the same `call_context` before restoring `ra`/`fp`.

`ffi_closure_asm` allocates a fresh `FRAME_LEN` frame, saves incoming FP and integer argument registers into the same `call_context` layout used by `ffi_call_asm`, loads `closure->cif`, `closure->fun`, and `closure->user_data` from the closure object, and calls `ffi_closure_inner` with pointers to the overflow stack and the saved register block. After the helper returns, it reloads `fa0`/`fa1` and `a0`/`a1` from the saved block so the caller receives the callback's result in normal ABI registers.

`ffi_go_closure_asm` is analogous, but it expects the Go closure pointer in `t2` and pulls fields from the Go closure layout before calling the same `ffi_closure_inner`.

## Dependencies
- `fficonfig.h`, `ffi.h`.
- RISC-V compiler defines selecting RV32/RV64 and FP ABI width.
- C-side helpers and data structures from `riscv/ffi.c`.

## Integration points
- The exact slot ordering in `FRAME_LEN` must match `call_context`.
- Both ordinary and Go closure trampolines eventually funnel into `ffi_closure_inner`.
- Return-register slots written here are later interpreted by C-side unmarshalling logic.

## Risks
- The unusual stack-switching strategy in `ffi_call_asm` is efficient but fragile: any change in `call_context` save-slot placement would also break unwind metadata and return restoration.
- FP register support is compile-time conditional, so configuration-specific testing matters.
- Closure entry expects the trampoline to preload the closure pointer into `t1` or `t2`; mismatched trampoline code would fail before reaching C.

## Test/build signals
- The file contains explicit comments documenting `call_context`, which is a strong maintenance contract with the C backend.
- `.cfi_*` directives indicate unwind-aware assembly.
- Separate entries for ordinary closures and Go closures show both modes are first-class supported.
