# Research: sources/gcc/libffi/src/microblaze/sysv.S

## Purpose
Implements MicroBlaze assembly glue for outbound calls and closure entry/return handling.

## Important APIs/data structures
- `ffi_call_SYSV`: allocates outgoing stack space, calls `ffi_prep_args`, loads six argument registers, invokes the target, and stores the result to memory based on explicit return type and size inputs.
- `ffi_closure_SYSV`: saves incoming registers, calls the C closure helper through the trampoline-provided function pointer, and reloads the correct return registers.
- Return labels `ffi_call_SYSV_store64`, `...store32`, `...store16`, `...store8` and closure-side equivalents.

## Control flow
`ffi_call_SYSV` saves callee state, stores its own arguments, allocates `cif->bytes`, calls the C packer, reloads `r5` through `r10` from the prepared stack image, and calls the target function. It then restores its frame and stores the result into the caller’s `rvalue` buffer according to runtime return type and size. `ffi_closure_SYSV` performs the inverse by snapshotting the six argument registers, passing both register and stack sources into `ffi_closure_call_SYSV`, then normalizing small signed returns before returning to the original caller.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. Expects argument images and return metadata from `sources/gcc/libffi/src/microblaze/ffi.c`.

## Integration points
This is the low-level execution half of the MicroBlaze port and is tightly coupled to its trampoline format and closure helper signature.

## Risks
Return handling depends on dynamic size tests rather than a compact flag enum, so call and closure code must agree exactly on `rtype` and `rsize`. Big-endian offset choices in load/store paths also need to remain synchronized with the C-side struct workaround.

## Test/build signals
Requires MicroBlaze assembler support. Good runtime tests cover 8/16/32/64-bit returns, struct-return closures, and large argument lists that spill beyond registers.
