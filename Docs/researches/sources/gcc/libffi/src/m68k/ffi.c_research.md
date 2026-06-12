# Research: sources/gcc/libffi/src/m68k/ffi.c

## Purpose
Implements the Motorola 68K libffi backend for outbound calls and closures, including cache-flushed trampoline generation and several return-classification variants for SysV and MiNT environments.

## Important APIs/data structures
- `ffi_prep_args(void *stack, extended_cif *ecif)`: writes arguments and returns an optional struct-value pointer consumed by assembly.
- Return-classification flags `CIF_FLAGS_*`: encode integer, floating, pointer, small-struct, and signed-subword returns.
- `ffi_prep_cif_machdep`, `ffi_call`: prepare return flags and call `ffi_call_SYSV`.
- `ffi_prep_incoming_args_SYSV`, `ffi_closure_SYSV_inner`: rebuild `avalue` for closures.
- `ffi_prep_closure_loc(...)`: emits a 16-byte trampoline and selects `ffi_closure_SYSV` vs `ffi_closure_struct_SYSV`.

## Control flow
Outbound flow starts in `ffi_prep_cif_machdep`, which reduces rich type information to compact flag bits. `ffi_call` allocates hidden storage for large struct returns, and `ffi_call_SYSV` asks `ffi_prep_args` to lay out stack arguments and possibly return a hidden struct pointer. Closure flow performs the inverse: `ffi_closure_SYSV_inner` reconstructs argument pointers from the incoming stack layout, calls user code, and returns the same flag bitmap so assembly can move results into data or FP registers.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, cache-flush APIs that vary by OS (`rtems`, `MiNT`, Linux `SYS_cacheflush`), and external assembly symbols `ffi_call_SYSV`, `ffi_closure_SYSV`, and `ffi_closure_struct_SYSV`.

## Integration points
Closely coupled to `sources/gcc/libffi/src/m68k/sysv.S` and `ffitarget.h`. The trampoline bytes, closure target choice, and cache flush length must match assembly expectations exactly.

## Risks
There are platform forks for MiNT and FP hardware availability, so behavior is not uniform across all m68k environments. Nested-struct returns are explicitly forced into memory-return mode. Cache flush correctness is critical because trampolines are emitted as raw instruction words.

## Test/build signals
Unsupported ABI paths use `FFI_ASSERT`. Build requirements vary by OS because of cache-flush APIs. Useful regression coverage includes FP returns with and without 68881 support, small-struct returns, MiNT-specific layout differences, and closure calls.
