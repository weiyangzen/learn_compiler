# Research: sources/gcc/libffi/src/csky/ffi.c

## Purpose
This file is the CSKY libffi backend in C. It marshals outbound arguments, classifies CSKY return conventions, reconstructs inbound closure arguments, and prepares runtime trampolines for closure callbacks.

## Important APIs/Data Structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: lays out arguments for outbound calls, including hidden structure-return pointers.
- `ffi_prep_cif_machdep` and `ffi_prep_cif_machdep_var`: finalize `cif->bytes` alignment and set `cif->flags`.
- `ffi_call(...)`: creates `extended_cif`, handles small-struct return buffering, and invokes `ffi_call_SYSV`.
- `ffi_closure_SYSV_inner(...)`: decodes a closure invocation and calls `closure->fun`.
- `ffi_prep_incoming_args_SYSV(...)`: reconstructs argument pointers from the saved incoming call frame.
- `ffi_prep_closure_loc(...)`: selects the closure entry stub and initializes the trampoline with `FFI_INIT_TRAMPOLINE`.
- Key data: `ffi_cif`, `extended_cif`, `ffi_closure`, `ffi_type`, and architecture macros such as `__CSKYABIV1__`, `__CSKYABIV2__`, and `__CSKYBE__`.

## Control Flow
- `ffi_prep_args` optionally writes a hidden return-pointer slot first for large struct returns, then aligns and stores each argument according to CSKY rules. Sub-word integers are widened to `int`; structs smaller than `int` are copied specially, with big-endian adjustment.
- `ffi_prep_cif_machdep` rounds stack usage to 8 bytes and classifies returns into register-sized scalar, 64-bit pair, or hidden-pointer struct return.
- `ffi_call` allocates a temporary for small struct returns that come back in registers, dispatches through the assembly helper, then copies the packed result back to user storage if needed.
- Closure invocation runs in reverse: `ffi_prep_incoming_args_SYSV` advances through the incoming frame, re-establishes argument pointers, and rewrites `*rvalue` when the caller passed a hidden struct-return pointer.
- `ffi_prep_closure_loc` copies a raw trampoline image, patches in context and target function, then flushes caches.

## Dependencies
- Headers: `ffi.h`, `ffi_common.h`, `stdlib.h`.
- Assembly companion: `ffi_call_SYSV`, `ffi_closure_SYSV`, `ffi_csky_trampoline`, `ffi_csky_cacheflush` from `csky/sysv.S`.
- Trampoline cache coherence depends on either `ffi_csky_cacheflush` or `__clear_cache`.

## Integration Points
- Generic libffi CIF setup calls the machine-dependent prep functions here.
- The closure allocator provides executable memory; this file initializes the per-closure trampoline body within that memory.
- Endianness and ABI-version macros influence both outbound and inbound marshaling, so the compiled object must match the target toolchain configuration.

## Risks
- The ABIV1 struct-alignment workaround is encoded manually; if the workaround is incomplete, only some aggregate signatures will fail.
- Small-struct handling is split between call setup, return-value copying, and big-endian fixups, increasing the chance of asymmetry between calls and closures.
- Cache-flush correctness is essential after trampoline writes; stale instruction cache would produce intermittent closure failures.

## Test/Build Signals
- No built-in tests are present; useful signals are CSKY libffi call/closure tests covering endianness, small structs, and large struct returns.
- Compile-time branching on `__CSKYABIV1__`, `__CSKYABIV2__`, and `__CSKYBE__` materially changes behavior, so target-matrix builds matter.
