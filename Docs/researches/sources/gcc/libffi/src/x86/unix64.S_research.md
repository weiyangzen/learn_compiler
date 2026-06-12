# Research: sources/gcc/libffi/src/x86/unix64.S

## Purpose
This file is the GNU-assembler implementation of the SysV x86-64 libffi call and closure backend. It consumes the register/stack blocks prepared by `x86/ffi64.c`, performs the actual foreign call, and reconstructs return values and closure arguments.

## Important APIs/data structures
- `ffi_call_unix64`: low-level call stub.
- Closure entries: `ffi_closure_unix64`, `ffi_closure_unix64_sse`, `ffi_go_closure_unix64`, and `ffi_go_closure_unix64_sse`.
- Optional static-trampoline alternate entries: `ffi_closure_unix64_alt` and `ffi_closure_unix64_sse_alt`.
- Optional page-aligned static `trampoline_code_table`.
- Uses return encoding and flags from `internal64.h`.

## Control flow
`ffi_call_unix64` relocates the return address into a synthetic frame, loads general and optional SSE argument registers from the prepared register block, adjusts `%rsp` to the stack-argument area, and calls the target function. After return it reloads flags and result address from the synthetic frame and dispatches through a return jump table to copy or reconstruct results from `%rax`, `%rdx`, `%xmm0`, `%xmm1`, or the x87 stack.

The closure entries save incoming GPR and/or XMM registers into a stack frame, load CIF/fun/user-data from either the trampoline payload or a Go closure object, compute pointers to the return buffer and overflow stack arguments, and call `ffi_closure_unix64_inner`. On return they restore the caller-visible return registers according to the encoded return mode.

When static trampolines are enabled, the file also emits the executable trampoline code table used by `tramp.c`. The code derives closure parameters by PC-relative loads and jumps into alternate closure entries that restore `%rsp`/%`r10` state first.

## Dependencies
- Built on `__x86_64__`.
- Includes `<fficonfig.h>`, `<ffi.h>`, `internal64.h`, and `asmnames.h`.
- Paired with `x86/ffi64.c` for structure layout and return-flag meanings.
- Uses `abort` through `PLT` for impossible return modes.

## Integration points
This file is the execution layer for the SysV x86-64 backend. `ffi64.c` builds the register block that starts with GPRs and SSE data in exactly the order this assembly loads. Static trampoline support integrates with `tramp.c` through `ffi_tramp_arch` and the assembled `trampoline_code_table`.

## Risks
The result reconstruction table is dense and depends on packed flags and size bits from `ffi64.c`. The file also relies on red-zone scratch space for some aggregate returns, so toolchain or ABI assumptions around stack usage matter. Any mismatch in `struct register_args` layout would corrupt both calls and closures.

## Test/build signals
Build signals include successful assembly with and without CET and correct linkage of alternate closure entries when static trampolines are enabled. Runtime confidence comes from SysV x86-64 tests covering SSE arguments, aggregate returns, closures, Go closures, and static trampolines.
