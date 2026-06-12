# Research: sources/gcc/libffi/src/java_raw_api.c

## Purpose
Implements libffi’s Java-specific raw API variant. It translates between normal `void **avalue` calling convention data and Java-style raw stack blocks, and it builds generic raw closures on targets that do not supply native Java raw support.

## Important APIs/data structures
- `ffi_java_raw_size(ffi_cif *cif)`: computes raw block size using Java stack-slot rules.
- `ffi_java_raw_to_ptrarray(...)` / `ffi_java_ptrarray_to_raw(...)`: convert between raw blocks and libffi argument pointer arrays.
- `ffi_java_rvalue_to_raw(...)` / `ffi_java_raw_to_rvalue(...)`: fix endian-sensitive return-value placement.
- `ffi_java_raw_call(...)`: generic bridge from raw blocks to normal `ffi_call`.
- `ffi_prep_java_raw_closure_loc(...)` / `ffi_prep_java_raw_closure(...)`: build closures that translate pointer-array arguments into `ffi_java_raw`.

## Control flow
For outbound calls, `ffi_java_raw_call` allocates an `avalue` array, decodes the Java raw block, invokes `ffi_call`, then normalizes the return image. For inbound closures, `ffi_java_translate_args` allocates a raw buffer, converts incoming `avalue` data into Java raw format, calls the user’s raw-closure callback, and then adjusts the returned value back into normal layout.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, generic `ffi_call`, and generic closure support. Compilation is gated by `NO_JAVA_RAW_API` and `FFI_NATIVE_RAW_API`. Unsupported types such as structs and complex values cause `abort()`.

## Integration points
Sits above target-specific call back ends and below any consumer expecting Java raw stack layout. It reuses libffi’s generic closure mechanism by installing `ffi_java_translate_args` as the closure callback hub.

## Risks
The code assumes a very specific 64-bit Java stack model where some values occupy two raw slots. Structs and complex arguments are explicitly unsupported, so callers must filter those out. Endian-sensitive shifts for big-endian 64-bit platforms are easy to regress.

## Test/build signals
Build succeeds wherever generic libffi raw and closure support exists. Runtime assertions are mostly `abort()` on unsupported types, so compatibility is determined by test coverage for argument translation, endianness, and closure round-trips.
