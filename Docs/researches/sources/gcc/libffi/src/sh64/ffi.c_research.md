# Research: sources/gcc/libffi/src/sh64/ffi.c

## Purpose
This file implements the SHmedia/SH64 libffi backend. It handles SH64-specific scalar widening, register/stack argument packing on 64-bit slots, return classification, closure trampoline generation, and closure argument reconstruction.

## Important APIs/data structures
- `return_type`
- `ffi_prep_args`
- `ffi_prep_cif_machdep`
- `ffi_call`
- `ffi_prep_closure_loc`
- `ffi_closure_helper_SYSV`
- Key ABI constants: `NGREGARG 8`, `NFREGARG 12`, plus extra CIF field `flags2`.

## Control flow
`return_type` maps small struct returns to scalar integer widths up to 64 bits; only larger structs remain memory returns.

`ffi_prep_args` writes the outgoing argument area in 64-bit slots. Sub-32-bit integers are sign- or zero-extended into 64-bit words; aligned 32-bit integers, pointers, and floats are also widened into 64-bit slots; naturally aligned 64-bit values copy directly; and everything else is copied as one or more 64-bit words. If the return value is passed indirectly, the hidden pointer occupies the first slot.

`ffi_prep_cif_machdep` computes both `cif->flags` and `cif->flags2`. `flags2` records the register classes used by early arguments: SH64 floats may consume FP-register pairs in a stateful way tracked by `fpair`, doubles may either use FP registers or fall back to integer slots, and other arguments consume 64-bit integer register slots. The main `flags` field stores only the effective return type.

`ffi_call` prepares `extended_cif`, allocates a temporary bounce buffer for small structs returned in registers, and calls the assembly bridge with both `flags` and `flags2`.

`ffi_prep_closure_loc` emits an eight-word trampoline that starts in SHcompact mode, hops into SHmedia mode, materializes both the closure entry address and the closure context, and branches to `ffi_closure_SYSV`. It then flushes both data and instruction caches. `ffi_closure_helper_SYSV` rebuilds `avalue` pointers from saved integer and FP register blocks, honoring SH64's packed-float pairing rules, and returns the effective `return_type` for assembly-driven register restoration.

## Dependencies
- Public headers: `ffi.h`, `ffi_common.h`.
- Standard library: `stdlib.h`.
- Assembly partner: `sh64/sysv.S`.

## Integration points
- `flags2` is consumed directly by `ffi_call_SYSV` in assembly to decide whether each early argument loads from integer or FP registers.
- The closure trampoline assumes the assembly entry can be reached via the mixed SHcompact/SHmedia sequence emitted here.
- Small-struct register returns share the same bounce-buffer pattern as the 32-bit SH backend.

## Risks
- The floating-point pairing state machine (`fpair`) is subtle and shared conceptually between call and closure code.
- Mixed-mode trampoline generation is architecture-specific and harder to audit than plain absolute-branch trampolines.
- SH64 widens many values into 64-bit slots; signedness bugs can emerge in both call and callback directions.

## Test/build signals
- The backend explicitly distinguishes 32-bit-aligned and 64-bit-aligned data paths.
- Cache flush instructions in trampoline setup show runtime code generation is required for closure tests.
- The separate `flags`/`flags2` contract is a strong signal that assembly and C must be kept in lockstep.
