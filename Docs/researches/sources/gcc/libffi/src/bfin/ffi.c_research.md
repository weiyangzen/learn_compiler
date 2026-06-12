# Research: sources/gcc/libffi/src/bfin/ffi.c

## Purpose
This file implements the Blackfin backend's C-side call marshalling. It classifies return types, prepares outbound stack arguments, and invokes the Blackfin assembly stub for direct calls.

## Important APIs/Data Structures
The key routines are `ffi_prep_cif_machdep`, `ffi_call`, and `ffi_prep_args`. Important constants are `MAX_GPRARGS` and the `FFIBFIN_RET_*` return codes mirrored in `sysv.S`. `extended_cif` carries `cif`, `avalue`, and `rvalue` into the assembly helper.

## Control Flow
`ffi_prep_cif_machdep` maps the return type to one of a few Blackfin return classes, using hidden-memory return only for larger structs. `ffi_call` stores the call metadata in an `extended_cif` and dispatches to `ffi_call_SYSV` when `cif->abi` is `FFI_SYSV`. `ffi_prep_args` then linearly copies each argument into the provided stack area, widening small integer values to full words and copying larger values verbatim.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `stdlib.h`, `stdio.h`, and the assembly implementation in `src/bfin/sysv.S`. The return codes must stay synchronized with the assembly jump table.

## Integration Points
This backend is simpler than the ARM-family ones: it uses `ffi_common.h` for shared types and hands almost all execution details to `ffi_call_SYSV`. The companion header `ffitarget.h` supplies the public ABI enum.

## Risks
The implementation handles direct calls only in the viewed source and does not show closure support, so capability assumptions should stay narrow. Struct returns larger than 8 bytes rely on a hidden pointer convention that must match caller expectations exactly.

## Test/Build Signals
Direct-call tests covering 8/16/32/64-bit returns and small versus large struct returns are the main runtime signals. Successful linkage with `sysv.S` is the build-time signal that the shared return-code contract still matches.
