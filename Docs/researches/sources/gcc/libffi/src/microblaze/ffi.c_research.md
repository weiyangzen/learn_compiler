# Research: sources/gcc/libffi/src/microblaze/ffi.c

## Purpose
Implements the MicroBlaze libffi backend for outbound calls and closures, including a target-specific big-endian workaround for small by-value structs.

## Important APIs/data structures
- `ffi_prep_args(void *stack, extended_cif *ecif)`: writes a stack/register image, including hidden struct-return pointers.
- `ffi_prep_cif_machdep`: validates `FFI_SYSV`.
- `ffi_call(...)`: prepares `extended_cif` and calls `ffi_call_SYSV` with explicit return-type and return-size metadata.
- `ffi_closure_call_SYSV(...)`: reconstructs a contiguous argument block from split register and stack sources.
- `ffi_prep_closure_loc(...)`: emits a seven-word trampoline that loads closure metadata and jumps to `ffi_closure_SYSV`.

## Control flow
Outbound calls are simple: `ffi_call` builds `extended_cif`, allocates struct return storage if needed, and relies on `ffi_call_SYSV` to invoke `ffi_prep_args` and the target. `ffi_prep_args` widens small integers and copies larger values directly, but on big-endian systems it right-aligns short struct values to match observed toolchain ABI behavior. Closure entry uses `ffi_closure_call_SYSV` to merge the first six argument registers with stacked arguments into one cloned buffer, rebuilds `avalue`, preserves hidden struct-return pointers, and reports the result type and size back to assembly.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`, and external assembly symbols `ffi_call_SYSV` and `ffi_closure_SYSV`.

## Integration points
Paired with `sources/gcc/libffi/src/microblaze/sysv.S` and `ffitarget.h`. The trampoline embeds absolute addresses of both `ffi_closure_SYSV` and `ffi_closure_call_SYSV`.

## Risks
The big-endian struct workaround is based on observed compiler behavior rather than a clean ABI rule, so it is fragile. Closure reconstruction assumes the stack clone is large enough to make all multiword arguments contiguous. Trampoline bytes are architecture-specific and not cache-flushed here, so platform expectations around self-modifying code matter.

## Test/build signals
Bad ABIs return `FFI_BAD_ABI`; other unexpected cases assert. Good regression coverage should include big-endian small-struct calls, 64-bit returns, closures, and struct returns via hidden pointers.
