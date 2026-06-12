# Research: sources/gcc/libffi/src/powerpc/ffi.c

## Purpose
This file is the top-level PowerPC `libffi` dispatcher. It selects the 32-bit Darwin/AIX or 64-bit Linux implementation, handles bounce buffering for small-struct returns, and exposes common call/closure/trampoline entry points.

## Important APIs/Data Structures
- `ffi_prep_types(ffi_abi abi)`: forwards long-double layout adjustments to the active backend.
- `ffi_prep_cif_machdep` / `ffi_prep_cif_machdep_var`: dispatch to `ffi_prep_cif_linux64*` or `ffi_prep_cif_sysv`.
- `ffi_call_int(...)`: common call wrapper that allocates a small-struct bounce buffer and invokes `ffi_call_SYSV` or `ffi_call_LINUX64`.
- `ffi_call`, `ffi_call_go`
- `ffi_prep_closure_loc`, `ffi_prep_go_closure`
- `ffi_tramp_arch(...)` under `FFI_EXEC_STATIC_TRAMP`

## Control Flow
All machine-dependent preparation and closure setup is delegated according to `POWERPC64`. The core logic here is `ffi_call_int`: it decides whether the selected ABI returns small structs or homogeneous aggregates through registers, allocates a 16-byte-aligned temporary buffer if needed, performs the backend call, and then copies only the meaningful bytes back into `rvalue` with endianness-aware padding adjustments.

## Dependencies
- `ffi.h`, `ffi_common.h`, `ffi_powerpc.h`, `internal.h`, `<tramp.h>`.
- Backend symbols from `ffi_darwin.c`, `ffi_linux64.c`, and assembly.

## Integration Points
- Bridges generic `libffi` APIs to `ffi_call_SYSV`, `ffi_call_LINUX64`, `ffi_prep_closure_loc_sysv`, and `ffi_prep_closure_loc_linux64`.
- Static trampoline support relies on external trampoline tables and platform-specific entry-point conventions.

## Risks
- The bounce-buffer logic is subtle and endian-sensitive, especially for small structs and ELFv2 homogeneous returns.
- This file assumes backend `flags` encode return semantics consistently across assembly and C helpers.
- A misrouted ABI dispatch would fail catastrophically because the backends use different stack layouts and return conventions.

## Test/Build Signals
- PowerPC32 and PowerPC64 builds exercise different code paths from the same source.
- Small-struct return tests are particularly important because this file exists largely to normalize those results.
