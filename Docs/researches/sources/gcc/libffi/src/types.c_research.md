# Research: sources/gcc/libffi/src/types.c

## Purpose
This file defines libffi's canonical exported `ffi_type` objects and a few small runtime query helpers. It centralizes the size, alignment, and type-id metadata that all ABI backends consume when classifying arguments and return values.

## Important APIs/data structures
- Query helpers: `ffi_get_version`, `ffi_get_version_number`, `ffi_get_default_abi`, `ffi_get_closure_size`.
- Exported type objects: `ffi_type_void`, integer types, `ffi_type_pointer`, floating types, and complex-number variants.
- Macros `FFI_TYPEDEF` and `FFI_COMPLEX_TYPEDEF` generate `ffi_type` definitions together with alignment-probing helper structs.

## Control flow
- There is little dynamic control flow: the helper functions return compile-time constants or `sizeof(ffi_closure)`.
- Type definitions are produced statically via macros that compute alignment using `offsetof(struct_align_*, x)`.
- Long-double handling branches at compile time; `__alpha__` has a compatibility override for 128-bit long double layout.

## Dependencies
- Includes `ffi.h` and `ffi_common.h`.
- Relies on public constants such as `FFI_VERSION_STRING`, `FFI_DEFAULT_ABI`, and `FFI_TYPE_*`.
- Uses C `_Complex` support for complex type objects.

## Integration points
- Every backend in this subset reads `ffi_type->size`, `alignment`, `type`, and sometimes `elements` to classify arguments and returns.
- The wasm backend explicitly validates `ffi_type` layout offsets against what this file and the headers imply.
- Tests that inspect predefined types or ABI classification ultimately depend on these objects being stable and exported.

## Risks
- Any mismatch between these definitions and header expectations would misclassify arguments across all architectures.
- The fake nonzero size/alignment for `ffi_type_void` is intentional; code that assumes true zero-sized metadata would be wrong.
- Long-double and complex handling remain target-sensitive; portability bugs are likely to surface first there.

## Test/build signals
- The file uses `LIBFFI_HIDE_BASIC_TYPES` to redefine basic exported types as `const`, which is a build/linkage compatibility signal.
- Compile-time `#error` checks on Alpha indicate ABI compatibility is treated as a hard build invariant.
- No file-local tests exist; coverage is indirect through virtually every call/closure test in the libffi testsuite.
