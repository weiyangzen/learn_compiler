# Research: sources/gcc/libgcc/config/arm/unaligned-funcs.c

## Purpose
This file implements ARM EABI helper functions for unaligned 4-byte and 8-byte loads/stores by using packed structs so the compiler generates safe byte-wise or target-appropriate accesses.

## Important APIs/data structures
- Exported helpers: `__aeabi_uread4`, `__aeabi_uwrite4`, `__aeabi_uread8`, `__aeabi_uwrite8`.
- Packed carrier structs: `struct u4 { int data; }` and `struct u8 { long long data; }`.

## Control flow
- Each read helper casts the pointer to the corresponding packed struct type and returns its `data` field.
- Each write helper stores the provided value into the packed field and returns the written value.
- There are no branches or retries; semantics rely entirely on the packed access representation.

## Dependencies
- Depends on compiler support for `__attribute__((packed))`.
- Has no external runtime dependencies.

## Integration points
- These are standard ARM EABI helper entry points used when unaligned accesses cannot be emitted directly or must conform to ABI helper naming.
- Libgcc supplies them so compiler-generated code can remain portable across ARM cores with different unaligned-access capabilities.

## Risks
- Correctness depends on the compiler honoring packed access semantics appropriately for the target.
- Performance may be poor on some targets because packed accesses can expand into multiple byte operations.
- The return-value-on-write ABI is intentional and should not be “simplified” away.

## Test/build signals
- Function names are canonical EABI helper symbols, making linkage behavior the main integration signal.
- The implementation’s minimalism suggests these helpers are intended to be transparent wrappers around compiler-generated packed accesses.
