# Research: sources/gcc/libffi/src/loongarch64/sysv.S

## Purpose
Provides the LoongArch64 assembly bridge for outbound calls, standard closures, Go closures, and optional static trampoline tables.

## Important APIs/data structures
- `ffi_call_asm`: loads a saved `call_context` into argument registers, switches to the prepared stack area, calls the target, and stores register returns back into the context.
- `ffi_closure_asm` and `ffi_go_closure_asm`: spill incoming argument registers, load closure metadata, and call `ffi_closure_inner`.
- `trampoline_code_table`: optional static trampoline pool when `FFI_EXEC_STATIC_TRAMP` is enabled.
- `FRAME_LEN`: shared frame-size macro based on saved FP and integer registers.

## Control flow
`ffi_call_asm` treats the caller-provided stack block as the callee’s stack, using the trailing `call_context` as its own temporary frame. It reloads FP and integer argument registers, performs the indirect call, and writes back only the return-capable registers. Closure entries do the inverse: they save all incoming registers into a local frame, fetch `cif`, callback, and user-data pointers from the trampoline or Go closure object, call `ffi_closure_inner`, then reload return registers and return normally.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. Expects C-side layouts from `sources/gcc/libffi/src/loongarch64/ffi.c` and trampoline metadata encoded according to `FFI_TRAMPOLINE_SIZE`.

## Integration points
This is the executable half of the LoongArch backend. It is tightly coupled to `call_context`, closure metadata placement after the trampoline, and static trampoline mapping support.

## Risks
The assembly assumes precise saved-context layout and uses scratch registers `t0`/`t1`/`t2` in trampolines. Any mismatch in closure metadata offsets or frame sizing will break calls or unwind behavior. Static trampoline tables also depend on executable mapping and page-size assumptions.

## Test/build signals
Requires LoongArch assembler support for CFI, FP instructions, and PC-relative addressing. Runtime validation should cover all ABI variants, closure entry paths, and optional static trampoline execution.
