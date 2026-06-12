# Research: sources/gcc/libffi/src/kvx/asm.h

## Purpose
Defines small KVX ABI constants shared by the C marshaling code and the assembly call stub.

## Important APIs/data structures
- `REG_ARGS_SIZE`: fixed register-argument spill area size for 12 eight-byte registers.
- `KVX_REGISTER_SIZE`, `KVX_ABI_SLOT_SIZE`: canonical slot width.
- `KVX_ABI_MAX_AGGREGATE_IN_REG_SIZE`: largest aggregate passed directly in register slots.

## Control flow
No executable logic exists. These constants determine stack sizing, struct passing thresholds, and how `ffi_prep_args` and `ffi_call_SYSV` interpret the argument image.

## Dependencies
Included from `sources/gcc/libffi/src/kvx/ffi.c` and `sources/gcc/libffi/src/kvx/sysv.S`.

## Integration points
Acts as the numeric contract between the C-side stack builder and the assembly stub’s register load offsets.

## Risks
Even a one-value mismatch would desynchronize register save/load offsets and corrupt every call. Because the file is tiny, accidental local edits are high impact.

## Test/build signals
Correctness is only visible through successful KVX call execution and ABI-conformance tests; there are no guards beyond preprocessor inclusion.
