# Research: sources/gcc/libffi/src/csky/sysv.S

## Purpose
This assembly file provides the CSKY SysV ABI glue for outbound foreign calls, closure entry, trampoline dispatch, and explicit instruction/data cache flushing.

## Important APIs/Data Structures
- `ffi_call_SYSV`: outbound-call helper, with separate implementations for `__CSKYABIV2__` and earlier ABI.
- `ffi_closure_SYSV`: closure entry stub that packages the live call frame for `ffi_closure_SYSV_inner`.
- `ffi_csky_trampoline`: template copied into each closure.
- `ffi_csky_cacheflush`: syscall/trap wrapper used after trampoline patching.
- The file also defines a `CSKY_FUNC_START` macro to standardize symbol emission and CFI metadata.

## Control Flow
- `ffi_call_SYSV` saves call-preserved state, allocates `cif->bytes`, calls `ffi_prep_args`, reloads the argument registers from the marshaled frame, then skips over the register-passed prefix before calling the target function.
- On return it restores the stack and stores register results into the caller-supplied return buffer for non-struct scalar returns and 64-bit returns; struct returns are assumed to already reside in caller memory.
- `ffi_closure_SYSV` captures stack/context, passes `closure`, `respp`, and `args` into `ffi_closure_SYSV_inner`, then reloads `a0` and `a1` from the scratch area so the user closure’s result becomes the machine return value.
- `ffi_csky_trampoline` saves incoming argument registers, loads patched context and function words, and jumps into the closure dispatcher.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Consumed by `csky/ffi.c`, which supplies `ffi_prep_args`, `ffi_closure_SYSV_inner`, and trampoline patching.
- Runtime cache maintenance depends on the target trap number used in `ffi_csky_cacheflush`.

## Integration Points
- The exact scratch-frame layout used by `ffi_closure_SYSV` is decoded by `ffi_prep_incoming_args_SYSV` in the C backend.
- `TRAMPOLINE_SIZE` and `FFI_TRAMPOLINE_SIZE` from `csky/ffitarget.h` must match the literal layout of `ffi_csky_trampoline`.
- `ffi_prep_closure_loc` copies this template and appends the context and function addresses immediately after the instruction bytes.

## Risks
- The ABIV1 and ABIV2 implementations are similar but not identical; a change applied to only one side can create architecture-version-specific corruption.
- Return handling is intentionally compact and trusts `cif->flags`; misclassification in C shows up here as wrong register writes.
- Cache-flush behavior is platform-specific and trap-based, so it is a likely portability and runtime-debugging hotspot.

## Test/Build Signals
- The file includes `.cfi_*` directives, which help unwinding/debugging but do not validate ABI correctness.
- The most meaningful tests are actual CSKY foreign-call and closure invocations across both ABI modes and both endianness configurations.
