# Research: sources/gcc/libffi/src/raw_api.c

## Purpose
This file provides the generic raw API adapters for libffi. It converts between libffi's normal pointer-array argument representation and the packed `ffi_raw` representation, and it builds generic raw-call/raw-closure support when a target does not provide a native raw ABI.

## Important APIs/data structures
- `ffi_raw_size(ffi_cif *cif)`: computes raw buffer size for a CIF.
- `ffi_raw_to_ptrarray(ffi_cif *cif, ffi_raw *raw, void **args)`: decodes raw storage into normal `void **` argument pointers.
- `ffi_ptrarray_to_raw(ffi_cif *cif, void **args, ffi_raw *raw)`: encodes normal arguments into raw storage.
- `ffi_raw_call(...)`: generic bridge from raw arguments to `ffi_call`.
- `ffi_prep_raw_closure_loc(...)` and `ffi_prep_raw_closure(...)`: install a translation shim so raw closures reuse ordinary closure backends.
- Internal shim: `ffi_translate_args`.
- Key structures: `ffi_cif`, `ffi_raw`, `ffi_raw_closure`, and ordinary `ffi_closure`.

## Control flow
`ffi_raw_size` iterates the CIF argument list and sums aligned storage requirements. Struct and complex arguments occupy pointer-sized slots because the raw API treats them by reference.

`ffi_raw_to_ptrarray` decodes a raw block according to type and endianness. On big-endian systems it adjusts sub-word integer pointers into the trailing bytes of each aligned slot; on little-endian systems it can point directly at the start of the slot. Struct and complex entries are dereferenced through the stored pointer field instead of in-place bytes.

`ffi_ptrarray_to_raw` performs the inverse transform: small integers are widened into the `ffi_raw` union fields, structs/complex values store the original pointer, pointers dereference one more level, and other types are copied bytewise into aligned raw storage.

If the target does not define `FFI_NATIVE_RAW_API`, `ffi_raw_call` allocates a temporary `void **` array with `alloca`, converts the raw block to normal arguments, and delegates to `ffi_call`. For closures, `ffi_prep_raw_closure_loc` installs `ffi_translate_args` as the ordinary closure callback; that shim re-encodes `avalue` into a raw buffer before invoking the user-provided raw closure function.

## Dependencies
- Public/libffi headers: `ffi.h`, `ffi_common.h`.
- Generic closure/call APIs: `ffi_call`, `ffi_prep_closure_loc`.
- Compile-time feature guards: `FFI_NO_RAW_API`, `FFI_NATIVE_RAW_API`, `FFI_CLOSURES`, `FFI_NO_STRUCTS`, `WORDS_BIGENDIAN`.

## Integration points
- Used only when the build enables the raw API.
- Sits above ordinary call and closure backends rather than replacing them.
- The raw closure preparation APIs depend on the platform closure implementation already working.

## Risks
- Endianness handling is fragile for sub-word integers; wrong byte offsets would misdecode raw arguments silently.
- Pointer semantics differ by type: `FFI_TYPE_POINTER` dereferences one extra level during encode/decode, while struct/complex values pass their address directly.
- Because the generic implementation allocates temporary arrays and re-encodes arguments, it adds overhead and depends on backend correctness twice: once for the ordinary call path and once for closure translation.

## Test/build signals
- The file is entirely feature-gated by raw-API configuration macros.
- It contains explicit big-endian and little-endian branches, so cross-endian tests are relevant.
- Successful raw-closure use exercises both generic translation code and the target's ordinary closure support.
