# Research: sources/gcc/libffi/src/wasm/ffitarget.h

## Purpose
This header defines the wasm-target libffi ABI surface, especially the distinction between raw wasm and Emscripten-flavored ABIs plus the extra CIF metadata needed for variadic support.

## Important APIs/data structures
- Typedefs: `ffi_arg`, `ffi_sarg`, `ffi_fp`.
- ABI enum values: `FFI_WASM32`, `FFI_WASM32_EMSCRIPTEN`, `FFI_WASM64`, `FFI_WASM64_EMSCRIPTEN`, with pointer-size-conditioned defaults.
- Capability macros: `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_TARGET_SPECIFIC_VARIADIC`, `FFI_EXTRA_CIF_FIELDS unsigned int nfixedargs`.

## Control flow
- No runtime control flow; this is compile-time target definition.
- Conditional compilation selects ABI names and defaults based on `__SIZEOF_POINTER__` and `__EMSCRIPTEN__`.

## Dependencies
- Intended to be included via `ffi.h`, not directly.
- Consumed directly by `wasm/ffi.c`, especially the ABI constants and `nfixedargs` extension.

## Integration points
- `FFI_EXTRA_CIF_FIELDS` is crucial: `wasm/ffi.c` reads `cif->nfixedargs` from C and from JS via memory layout macros.
- `FFI_TRAMPOLINE_SIZE 4` indicates wasm closures do not use native code stubs like x86/VAX ports; the actual implementation is table-slot-based.
- The default ABI switches to Emscripten variants when `__EMSCRIPTEN__` is present, matching the JS-heavy backend.

## Risks
- Any change to the extra CIF field layout must be mirrored in `wasm/ffi.c`'s `_Static_assert` offsets and JS memory accessors.
- The presence of nominal raw wasm ABI constants can be misleading because the implementation file focuses on the Emscripten variants.

## Test/build signals
- The header hard-fails on unknown pointer sizes, which is a clear portability boundary.
- `FFI_TARGET_SPECIFIC_VARIADIC` is a strong signal that generic variadic handling is insufficient for this backend and should be tested through the Emscripten path.
