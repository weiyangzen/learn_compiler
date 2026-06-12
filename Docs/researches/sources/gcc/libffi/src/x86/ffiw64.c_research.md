# Research: sources/gcc/libffi/src/x86/ffiw64.c

## Purpose
This file implements the Win64 and GNUW64 x86-64 libffi backend. It handles Microsoft x64 calling convention details, GNU long-double/complex quirks, and closure support that pairs with the `win64.S` assembly stubs.

## Important APIs/data structures
- CIF preparation: `ffi_prep_cif_machdep` or hidden `ffi_prep_cif_machdep_efi64` aliasing through `EFI64`.
- Call paths: `ffi_call`, `ffi_call_go`, and internal `ffi_call_int`.
- Closure setup: `ffi_prep_closure_loc`, `ffi_prep_go_closure`, and `ffi_closure_win64_inner`.
- `struct win64_call_frame`: metadata passed to assembly for result decoding.
- `struct win64_closure_frame`: assembly-populated frame containing integer arg slots, floating arg mirrors, and return storage.

## Control flow
`ffi_prep_cif_machdep` validates ABI, then maps the declared return type into one of the Win64 assembly return cases. Small structs of size 1, 2, 4, or 8 are converted into integer-like returns; larger structs and GNU long doubles return indirectly. It also computes the stack slot count, always reserving at least the four Win64 home slots.

`ffi_call_int` copies large by-value structs to temporary storage, allocates argument slots plus a `win64_call_frame`, inserts the hidden return pointer for indirect struct returns, and serializes each argument either by value in an 8-byte slot or by reference for larger aggregates. It then enters `ffi_call_win64`.

`ffi_closure_win64_inner` reconstructs `avalue[]` from the assembly frame, accounting for the duplicated integer/floating register views used by the Microsoft ABI. For indirect struct returns it captures the caller's return buffer pointer and arranges to return that same pointer in `rax`.

## Dependencies
- Built on `__x86_64__` or `_M_AMD64`.
- Includes `ffi.h`, `ffi_common.h`, and `<tramp.h>`.
- Uses `win64.S` or `win64_intel.S` for low-level call and closure entry.
- Integrates with `tramp.c` for static trampolines when enabled.

## Integration points
This is the C-side companion to `x86/win64.S`. `x86/ffitarget.h` selects the ABI values and small-struct type IDs used here, while assembly consumes `cif->flags` exactly as encoded by this file. The `EFI64` aliasing also lets the SysV x86-64 backend delegate Win64-style behavior here.

## Risks
The Win64 ABI has strict slot/home-space rules and separate float/int register views, so mis-serializing an argument can fail even when sizes look correct. GNUW64's `long double` and complex handling deliberately diverge from plain `FFI_WIN64`, making mixed-toolchain compatibility a persistent risk.

## Test/build signals
Signals include correct compilation under both native Win64 and cross-compiled Unix-hosted GNUW64/EFI64 builds, plus tests that stress small-struct returns, indirect struct returns, float register paths, and closures. Static-trampoline-enabled builds should also exercise `ffi_closure_win64_alt`.
