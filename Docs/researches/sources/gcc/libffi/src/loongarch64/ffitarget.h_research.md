# Research: sources/gcc/libffi/src/loongarch64/ffitarget.h

## Purpose
Defines the LoongArch64 libffi ABI surface, including ABI variants for soft, single-float, and double-float modes plus closure-related CIF extensions.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: native LoongArch word types.
- `enum ffi_abi`: `FFI_LP64S`, `FFI_LP64F`, `FFI_LP64D`, with `FFI_DEFAULT_ABI` chosen from compiler float-mode macros.
- `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_TRAMPOLINE_SIZE`.
- `FFI_EXTRA_CIF_FIELDS`: adds `loongarch_nfixedargs` to `ffi_cif`.
- `FFI_TARGET_SPECIFIC_VARIADIC`: advertises custom vararg handling.

## Control flow
This header drives compile-time ABI selection. The extra CIF field is populated by the C backend and used to decide whether float arguments should still follow fixed-argument register rules.

## Dependencies
Must be included through `ffi.h`. Explicitly checks `__loongarch__`, `__loongarch64`, and float-mode compiler defines.

## Integration points
Consumed by `sources/gcc/libffi/src/loongarch64/ffi.c` and `sysv.S`. The trampoline size must match the dynamic trampoline sequence emitted in closure setup.

## Risks
Incorrect compiler float-mode defines will select the wrong default ABI. The CIF extension and trampoline-size contract are easy to break if the backend evolves without matching header updates.

## Test/build signals
Build-time preprocessor errors catch unsupported target/compiler combinations early. Runtime behavior depends on ABI-specific tests rather than anything inside the header.
