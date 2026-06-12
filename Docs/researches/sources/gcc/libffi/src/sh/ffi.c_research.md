# Research: sources/gcc/libffi/src/sh/ffi.c

## Purpose
This file implements the SuperH libffi backend for SH SYSV. It classifies return shapes, writes outgoing arguments into the stack/register image expected by assembly, computes compact flag encodings for register classes, and handles closure trampoline setup plus closure argument reconstruction.

## Important APIs/data structures
- Classification helpers:
  - `simple_type`
  - `return_type`
- Argument marshalling: `ffi_prep_args`
- CIF setup: `ffi_prep_cif_machdep`
- Call entry: `ffi_call`
- Closure support:
  - `ffi_prep_closure_loc`
  - `ffi_closure_helper_SYSV`
- Important compile-time knobs:
  - `NGREGARG 4`
  - `NFREGARG 8` on SH4
  - `STRUCT_VALUE_ADDRESS_WITH_ARG`

## Control flow
`return_type` maps struct returns into one of several ABI-relevant categories. Single-element structs may collapse to scalar integer or FP returns, some structs up to two words can use the `r0/r1` pair, and only larger or more complex structs are treated as memory returns.

`ffi_prep_args` fills two logical regions in sequence. It first writes values that can live in incoming register slots, respecting SH4 FP register allocation for `float`/`double` and reserving a hidden struct-return pointer when `return_type` says the ABI uses one. It then makes a second pass to write overflowed arguments onto the stack, replaying the same register-allocation decisions so only the spilled arguments are copied there. Small integers are explicitly widened to `int` slots.

`ffi_prep_cif_machdep` encodes register usage into `cif->flags`. On SH4 it records up to 12 register-class entries using two bits per consumed slot, distinguishing FP and integer register occupants; on non-SH4 it records integer-slot occupancy only. The high byte stores the effective return type expected by assembly.

`ffi_call` prepares an `extended_cif`, allocates a temporary bounce buffer when a small struct is returned in registers, and delegates to `ffi_call_SYSV`. After the call it copies small-struct bounce results back into the caller buffer if needed.

`ffi_prep_closure_loc` writes a four-word trampoline that loads the closure context and entry point, setting the T bit differently depending on whether the callback must return a struct via `r2`. `ffi_closure_helper_SYSV` reconstructs `avalue` first from saved register areas and then from stack overflow slots, again replaying the ABI's GPR/FPR allocation rules, before invoking the user callback and returning the effective return-type code to assembly.

## Dependencies
- Public headers: `ffi.h`, `ffi_common.h`.
- Standard library: `stdlib.h`.
- Assembly partner: `sh/sysv.S`.
- SH4 icache helper `__ic_invalidate` when available.

## Integration points
- `ffi_call_SYSV` consumes `cif->flags` and the stack layout emitted by `ffi_prep_args`.
- The closure trampoline must match the expectation that `ffi_closure_SYSV` receives the closure pointer in `r3`.
- `return_type` is used by both call and closure paths, so it is the central ABI policy function.

## Risks
- Register-allocation logic is duplicated across call marshalling and closure unmarshalling; divergences would break callbacks without breaking outgoing calls, or vice versa.
- `STRUCT_VALUE_ADDRESS_WITH_ARG` changes whether the hidden return pointer consumes a GPR slot, so vendor/compiler differences matter.
- Small-struct returns rely on a bounce buffer and post-copy, which is easy to overlook during maintenance.

## Test/build signals
- The file contains major SH4 versus non-SH4 branches, so FP-capable and non-FP-capable testing matters.
- Endianness-specific byte offsets (`OFS_INT8`, `OFS_INT16`) show that callback decoding needs endian coverage.
- Closure support includes icache invalidation on SH4, signaling runtime-generated code paths.
