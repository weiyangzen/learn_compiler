# Research: sources/gcc/libffi/src/arc/ffi.c

## Purpose
This file implements the ARC backend's call marshalling and closure reconstruction. It classifies return conventions, serializes arguments into ARC register/stack form, creates closure trampolines, and unmarshals saved register/stack state back into `avalue[]` for callbacks.

## Important APIs/Data Structures
Important routines are `ffi_prep_cif_machdep`, `marshal_atom`, `marshal`, `unmarshal_atom`, `unmarshal`, `passed_by_ref`, `ffi_call_int`, `ffi_call`, `ffi_call_go`, `ffi_prep_closure_loc`, `ffi_prep_go_closure`, and `ffi_closure_inner`. Important structures are `call_context` with `r[8]` plus a scratch frame and `call_builder`, which tracks integer-register usage, stacked arguments, and temporary structure-copy storage.

## Control Flow
`ffi_prep_cif_machdep` derives a compact return flag from the return type. `ffi_call_int` allocates stack space for stacked arguments, structure copies, and a register-save area; it marshals a hidden return pointer when needed, serializes all arguments through `marshal`, then enters `ffi_call_asm`. After the call it resets the builder and unmarshals the result from the saved register area. For closures, `ffi_prep_closure_loc` emits a small architecture-specific trampoline and flushes the instruction cache; `ffi_closure_inner` unmarshals incoming arguments from the saved register/stack state, invokes the user callback, and marshals the return value back into the same register area for assembly to return.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `stdint.h`, `stdlib.h`, `sys/cachectl.h`, and the ARC assembly file `arcompact.S`. Endianness and pointer-size conditionals are driven by target compiler macros.

## Integration Points
The public ABI selection in `ffitarget.h` determines whether this backend is built for `FFI_ARCOMPACT` or `FFI_ARC64`. The trampoline bytes written here jump into `ffi_closure_asm`, so closure correctness spans both this file and the assembly file.

## Risks
The backend mixes ARC32 and ARC64 behavior with many `#if` branches, and the by-reference thresholds differ by mode. Trampoline instruction words are manually encoded and endian-adjusted, so any architecture or assembler assumption shift can break closures without affecting direct calls.

## Test/Build Signals
Important signals are tests for pass-by-reference structures, small scalar extension, closure invocation, and cache-flushed trampolines on both ARC32 and ARC64. Successful `cacheflush()`-backed trampoline execution is especially important because the code writes instructions into data memory.
