# Research: sources/gcc/libffi/src/x86/ffi64.c

## Purpose
This file implements the System V x86-64 libffi backend and shares some dispatch logic with EFI64/GNUW64 variants. It classifies arguments and returns according to the x86-64 psABI, marshals them into register and stack areas, and prepares closure trampolines.

## Important APIs/data structures
- ABI classification helpers: `merge_classes`, `classify_argument`, and `examine_argument`.
- CIF/call APIs: `ffi_prep_cif_machdep`, `ffi_call`, `ffi_call_go`, and internal `ffi_call_int`.
- Closure support: `ffi_prep_closure_loc`, `ffi_closure_unix64_inner`, and `ffi_prep_go_closure`.
- Static trampoline hook: `ffi_tramp_arch`.
- `struct register_args`: packed outgoing register block for `ffi_call_unix64`.
- Register-class enum `x86_64_reg_class` and return encoding constants from `internal64.h`.

## Control flow
The first phase is classification. `classify_argument` recursively walks scalars, structs, and complex types into psABI register classes; `examine_argument` converts those classes into required GPR/SSE counts. `ffi_prep_cif_machdep` then determines the return encoding, tracks whether a hidden return pointer is needed, and computes how many arguments spill to the stack.

`ffi_call_int` allocates a combined register block and stack block, inserts the hidden return pointer if required, and for each argument either copies bytes to the stack or packs chunks into GPR/SSE slots according to the computed classes. It records the SSE register count in `rax` and passes the whole block to `ffi_call_unix64`.

`ffi_closure_unix64_inner` reconstructs `avalue[]` from the saved register block and stack argument area supplied by assembly, normalizes indirect struct returns, invokes the user callback, and returns a compact flag telling assembly how to move the buffered result back into `%rax`, `%rdx`, `%xmm0`, `%xmm1`, or the x87 stack.

## Dependencies
- Includes `ffi.h`, `ffi_common.h`, `<tramp.h>`, and `internal64.h`.
- Calls assembly entry points from `unix64.S`.
- Delegates `FFI_EFI64` and `FFI_GNUW64` CIF/closure handling to functions defined in `ffiw64.c` when not in ILP32 mode.
- Uses static trampolines through the generic `tramp.c` manager when available.

## Integration points
This file sits at the center of 64-bit Unix-style x86 libffi. `unix64.S` consumes its `struct register_args` layout and return flags. `x86/ffitarget.h` selects ABI enum values and closure support, while `internal64.h` defines the return and trampoline constants shared with assembly and static trampoline code.

## Risks
The psABI classifier is the critical risk area. It must stay in sync with GCC's own classification logic, and the file explicitly warns about that. Subtle cases include zero-sized structs, multiword SSE aggregates, hidden return pointers, and LLVM-specific sign-extension workarounds for integer register arguments.

## Test/build signals
Useful signals are successful builds across SysV, x32, and GNUW64/EFI64 variants plus tests that stress struct returns, SSE arguments, complex types, closures, and Go closures. The `ffi_tramp_arch` hook is another indicator that static trampoline closure tests should exercise this path on x86-64.
