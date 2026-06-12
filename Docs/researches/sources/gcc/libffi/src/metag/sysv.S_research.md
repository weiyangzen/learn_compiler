# Research: sources/gcc/libffi/src/metag/sysv.S

## Purpose
Implements the Meta assembly bridge for outbound calls, closure entry, and the shared trampoline template copied into closure objects.

## Important APIs/data structures
- Macro families `SAVE_ARGS`, `SAVE_REGS`, `RET_ARGS`, `RET_REGS`: encode the Meta calling convention boilerplate.
- `ffi_call_SYSV`: allocates argument space, calls `ffi_prep_args`, invokes the foreign function, and stores the result.
- `ffi_closure_SYSV`: bridges from trampoline entry into `ffi_closure_SYSV_inner`.
- `ffi_metag_trampoline`: instruction template copied by `ffi_init_trampoline`.

## Control flow
`ffi_call_SYSV` saves argument registers, creates a new frame, expands the stack for the outgoing call image, calls `ffi_prep_args`, reloads saved arguments from the prepared area, and branches to the target function. After the call it stores returns based on the `FFI_TYPE_*` flag and unwinds the Meta frame. `ffi_closure_SYSV` assumes the trampoline has already loaded the closure pointer, allocates local return space, calls the C closure helper, and copies integer or double-width results back into return registers before returning.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. Relies on frame layout and flag choices established by `sources/gcc/libffi/src/metag/ffi.c`.

## Integration points
This file is the execution counterpart to the Meta C backend. The `ffi_metag_trampoline` symbol is copied verbatim into closure trampolines by `ffi_init_trampoline`.

## Risks
The code mixes handwritten frame comments with raw Meta instructions, making maintenance difficult without ISA familiarity. Trampoline correctness depends on both the template bytes and the patch offsets used by the C code.

## Test/build signals
Requires Meta assembler support and working cache-writeback builtins from the C side. Runtime tests should cover closure entry through copied trampolines and the small-struct return path.
