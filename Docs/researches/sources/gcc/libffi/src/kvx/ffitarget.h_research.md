# Research: sources/gcc/libffi/src/kvx/ffitarget.h

## Purpose
Defines KVX libffi ABI types, target-private return-extension codes, and feature flags.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: native KVX argument carriers.
- `enum ffi_abi`: exposes `FFI_SYSV`.
- `enum kvx_intext_method`: describes how assembly should sign- or zero-extend small integer returns.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_TARGET_SPECIFIC_VARIADIC`, `FFI_TARGET_HAS_COMPLEX_TYPE`: feature switches.

## Control flow
The header has no runtime flow, but the `kvx_intext_method` values drive a jump-table dispatch in `sysv.S`, and the variadic flag tells the generic core this backend has custom vararg behavior.

## Dependencies
Included through `ffi.h`. Used by both C and assembly parts of the KVX port.

## Integration points
Paired with `sources/gcc/libffi/src/kvx/ffi.c` and `sources/gcc/libffi/src/kvx/sysv.S`. The trampoline size is zero because closures are intentionally unsupported even though `FFI_CLOSURES` is enabled for build compatibility.

## Risks
Advertising closures with zero trampoline size is easy to misuse unless callers check `ffi_prep_closure_loc` results. Any renumbering of `kvx_intext_method` breaks assembly return handling.

## Test/build signals
Build-time inclusion is straightforward. Runtime validation depends on outbound-call tests for small signed and unsigned integer returns and on callers correctly rejecting unsupported closure setup.
