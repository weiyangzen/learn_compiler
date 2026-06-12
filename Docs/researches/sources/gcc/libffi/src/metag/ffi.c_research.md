# Research: sources/gcc/libffi/src/metag/ffi.c

## Purpose
Implements the Meta libffi backend, including reverse-growing stack marshaling, return-type classification, call dispatch, trampoline initialization, and closure argument reconstruction.

## Important APIs/data structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: writes arguments backward from the top of the reserved area and returns the portion that should appear in registers.
- `ffi_prep_cif_machdep`: validates and sizes argument space, then classifies returns as scalar, 64-bit, small-struct, or memory-return struct.
- `ffi_call(...)`: optionally routes small struct returns through a temporary `double`.
- `ffi_init_trampoline(...)`: copies a template trampoline and patches in closure context and entrypoint addresses.
- `ffi_prep_closure_loc`, `ffi_closure_SYSV_inner`, `ffi_prep_incoming_args_SYSV`: closure setup and argument decoding.

## Control flow
Unlike many backends, `ffi_prep_args` decrements the working stack pointer as it places each argument and hidden struct-return pointer. `ffi_prep_cif_machdep` recomputes `cif->bytes` explicitly instead of trusting the generic layer, then encodes return behavior. `ffi_call` prepares `extended_cif`, uses a temporary buffer for small struct returns that travel in registers, and calls `ffi_call_SYSV`. Closures use the trampoline template to reach `ffi_closure_SYSV_inner`, which reconstructs `avalue`, may replace `rvalue` with a caller-provided struct address, and returns the same flag used by assembly writeback.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`, Meta cache builtins, and assembly symbols `ffi_call_SYSV`, `ffi_closure_SYSV`, and `ffi_metag_trampoline`.

## Integration points
Paired with `sources/gcc/libffi/src/metag/sysv.S` and `ffitarget.h`. The hardcoded trampoline size and copied instruction template must stay synchronized with the assembly definition.

## Risks
Backward stack construction and manual alignment are easy to misunderstand. The small-struct return temp-buffer path depends on copying exactly the register-return bytes back into user storage. Raw trampoline patching plus explicit cache management make closure support sensitive to ISA or toolchain changes.

## Test/build signals
`FFI_BAD_TYPEDEF` and `FFI_ASSERT` catch some invalid inputs. Build requires Meta-specific builtins and assembler support. Strong tests should cover backward-packed arguments, struct returns on both sides of the 64-bit threshold, and closures.
