# Research: sources/gcc/libffi/src/moxie/ffi.c

## Purpose
This file is the Moxie `libffi` ABI implementation. It prepares outbound call frames, classifies return handling, invokes the architecture-specific assembly call stub, and reconstructs inbound arguments for closure callbacks.

## Important APIs/Data Structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: serializes arguments into the temporary call frame and returns the point where register arguments begin.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: stores return metadata in `cif->flags` and 8-byte aligns `cif->bytes`.
- `ffi_call(...)`: builds `extended_cif`, bounce-copies struct arguments, allocates struct return storage when needed, and dispatches to `ffi_call_EABI`.
- `ffi_closure_eabi(...)`: decodes register/stack arguments for closure trampolines.
- `ffi_prep_closure_loc(...)`: writes a 12-byte trampoline that loads the closure pointer into `$r12` and jumps to `ffi_closure_eabi`.

## Control Flow
Outbound calls go through `ffi_call`, which may allocate return storage and by-value struct copies, then calls the EABI assembly helper with `ffi_prep_args`. `ffi_prep_args` emits a hidden struct-return pointer first, widens sub-`int` integers to 32 bits, passes structs by pointer, and returns the register-window base. Inbound closure calls enter `ffi_closure_eabi`, which rebuilds `avalue` from six saved register words plus stack overflow words, handles split 8-byte values, then calls `closure->fun`.

## Dependencies
- `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`.
- External assembly entry point `ffi_call_EABI`.
- Closure trampoline contract that places the closure object in `$r12`.

## Integration Points
- Consumes `ffi_cif`, `ffi_type`, and `extended_cif` from core `libffi`.
- Pairs with `sources/gcc/libffi/src/moxie/ffitarget.h` for ABI selection and trampoline size.
- Expects assembly trampolines and call stubs generated elsewhere in the Moxie port.

## Risks
- Struct arguments are always redirected through pointer slots, so mistakes in caller-side by-value copying will surface as ABI corruption.
- The closure path has delicate logic for 8-byte values split between the last register and stack spill area.
- Return classification uses raw sizes and `FFI_TYPE_STRUCT`; any ABI extension would need coordinated updates with assembly.

## Test/Build Signals
- Builds only when the Moxie target selects `FFI_EABI`.
- Uses `FFI_ASSERT` heavily, so debug builds can catch unsupported type paths early.
- Successful integration depends on trampoline size matching `FFI_TRAMPOLINE_SIZE` and on the assembly stub honoring the register/stack layout described here.
