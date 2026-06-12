# Research: sources/gcc/libffi/src/kvx/ffi.c

## Purpose
Implements the KVX libffi call path. It computes argument area sizes, packs arguments according to the KVX SysV ABI, handles integer return extension rules, and invokes the assembly call helper. Closure setup is deliberately unimplemented.

## Important APIs/data structures
- `struct ret_value`: four-register return capture used for small aggregate writeback.
- `ffi_prep_cif_machdep` / `ffi_prep_cif_machdep_var`: store return-size metadata in `cif->flags`.
- `ffi_prep_args(char *stack, unsigned int arg_slots_size, extended_cif *ecif)`: writes register-slot arguments and by-value aggregate payloads.
- `handle_small_int_ext(...)`: maps small integer return types to the `kvx_intext_method` enum.
- `ffi_call(...)`: sizes register slots plus out-of-line large-struct storage, then calls `ffi_call_SYSV`.
- `ffi_prep_closure_loc(...)`: returns `FFI_BAD_ABI`, documenting missing closure support.

## Control flow
`ffi_call` first scans all arguments to separate register-slot usage from extra storage needed for large by-value structs. It then builds `extended_cif`, aligns total stack allocation to the KVX ABI, computes the writeback size and any required sign/zero extension mode, and transfers control to `ffi_call_SYSV`. `ffi_prep_args` fills the register/stack image; aggregates larger than four slots are copied into a side area and passed indirectly.

## Dependencies
Depends on `fficonfig.h`, `ffi.h`, `ffi_common.h`, `asm.h`, the `kvx_intext_method` enum from `ffitarget.h`, and external assembly symbol `ffi_call_SYSV`.

## Integration points
Coupled to `sources/gcc/libffi/src/kvx/sysv.S` for actual register setup and return extension. Shares slot-size constants with `sources/gcc/libffi/src/kvx/asm.h`.

## Risks
Closures are advertised in headers but not implemented here, so consumers must tolerate `FFI_BAD_ABI`. Return writeback relies on assembly and C agreeing on which results live in registers versus memory. Large-aggregate indirect passing also assumes the KVX ABI’s hidden storage rules remain stable.

## Test/build signals
Unsupported cases call `abort()` or print an error under impossible-size paths. Debug builds can assert register-area alignment. There are no embedded tests; the main signals are successful KVX builds and outbound-call ABI tests.
