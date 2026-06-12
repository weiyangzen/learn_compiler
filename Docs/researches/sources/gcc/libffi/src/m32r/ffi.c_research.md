# Research: sources/gcc/libffi/src/m32r/ffi.c

## Purpose
Implements outbound libffi calls for the M32R port. It builds the stack argument image, classifies return types, handles by-value struct quirks, and delegates register transfer to assembly.

## Important APIs/data structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: aligns and writes arguments, including hidden struct-return pointers and special treatment for large structs.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: maps returns onto `FFI_TYPE_INT`, `FFI_TYPE_DOUBLE`, `FFI_TYPE_STRUCT`, or `FFI_TYPE_VOID`.
- `ffi_call(...)`: allocates temporary struct return space and copies large struct arguments so they are passed by value before calling `ffi_call_SYSV`.

## Control flow
`ffi_call` prepares `extended_cif`, clones any struct argument larger than four bytes, and invokes `ffi_call_SYSV`. `ffi_prep_args` then emits the stack layout: a hidden return pointer for large struct returns, widened subword integers, inline small structs, indirect large structs, and raw copies for 64-bit values. After the assembly stub returns, `ffi_call` fixes up packed small-struct results for alignment-sensitive cases.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`, and external assembly function `ffi_call_SYSV`.

## Integration points
Works with `sources/gcc/libffi/src/m32r/sysv.S` and uses ABI declarations from `ffitarget.h`. There is no closure support despite a trampoline-size macro existing in the header.

## Risks
The post-call small-struct fixups are byte-layout sensitive and encode ABI assumptions directly. Struct handling changes based on size and alignment, so compiler ABI drift would be dangerous. Because there are no closures, any higher-level consumer expecting them must fail elsewhere.

## Test/build signals
Unsupported paths hit `FFI_ASSERT`. Build success requires M32R assembler glue. Useful tests are outbound calls involving subword integers, 64-bit values, and structs of sizes 1 through 8 and larger than 8.
