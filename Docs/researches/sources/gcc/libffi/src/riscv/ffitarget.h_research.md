# Research: sources/gcc/libffi/src/riscv/ffitarget.h

## Purpose
This header defines the RISC-V-specific ABI enum, target feature macros, trampoline sizing, and extra `ffi_cif` fields used by the RISC-V backend.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: word-sized integer carrier types.
- `ffi_abi`: currently `FFI_SYSV` plus several intentionally unused compatibility placeholders.
- Feature macros:
  - `FFI_CLOSURES`
  - `FFI_GO_CLOSURES`
  - `FFI_TRAMPOLINE_SIZE 24`
  - `FFI_NATIVE_RAW_API 0`
  - `FFI_EXTRA_CIF_FIELDS unsigned riscv_nfixedargs; unsigned riscv_unused;`
  - `FFI_TARGET_SPECIFIC_VARIADIC`

## Control flow
There is no runtime logic. The main preprocessor decisions are the compile-time architecture sanity check and the opt-in of RISC-V-specific variadic handling through extra CIF fields.

## Dependencies
- Must be included through `ffi.h`.
- Consumed by `riscv/ffi.c` and `riscv/sysv.S`.

## Integration points
- `riscv_nfixedargs` is populated by the C backend so both call marshalling and closure unmarshalling can distinguish named from variadic arguments.
- `FFI_TRAMPOLINE_SIZE` fixes the size of the inline machine-code trampoline written by `ffi_prep_closure_loc`.

## Risks
- The enum leaves placeholder values for ABI compatibility with an older Berkeley patch; removing or renumbering them would be an ABI break.
- If `FFI_TRAMPOLINE_SIZE` diverges from the actual emitted six-word trampoline, closure field offsets will be wrong.

## Test/build signals
- The `#error` on non-RISC-V compilers is a configuration sanity check.
- Feature macros signal support for both ordinary closures and Go closures but not a native raw API.
