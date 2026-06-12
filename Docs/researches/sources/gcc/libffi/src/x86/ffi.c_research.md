# Research: sources/gcc/libffi/src/x86/ffi.c

## Purpose
This file implements the 32-bit x86 libffi backend in C. It classifies return conventions for multiple x86 ABIs, marshals arguments into stack/register layouts, drives the `ffi_call_i386` assembly stub, and prepares dynamic or static closure trampolines.

## Important APIs/data structures
- CIF preparation: `ffi_prep_cif_machdep`.
- Call entry points: `ffi_call`, `ffi_call_go`, and internal `ffi_call_int`.
- Closure helpers: `ffi_closure_inner`, `ffi_prep_closure_loc`, `ffi_prep_go_closure`, and `ffi_prep_raw_closure_loc`.
- Raw API support: `ffi_raw_call`.
- `struct call_frame`: stack-adjacent metadata consumed by `ffi_call_i386`.
- `struct abi_params`: per-ABI register/stack direction policy table.
- Return encoding constants from `internal.h`, such as `X86_RET_INT32`, `X86_RET_STRUCTPOP`, and `X86_RET_STRUCTARG`.

## Control flow
`ffi_prep_cif_machdep` first validates the requested ABI, then maps the return `ffi_type` to a compact flag encoding that tells assembly how to retrieve or postprocess the result. It also computes outgoing argument bytes, respecting ABI-specific alignment quirks.

`ffi_call_int` allocates a stack block containing argument space plus a `call_frame`, chooses a temporary return buffer when needed, stores any hidden structure-return pointer either in registers or on the stack depending on ABI, then serializes each argument. Small scalars are widened through `extend_basic_type`, while larger aggregates are copied with alignment and special register-cutoff logic for `thiscall`/`fastcall`. Finally it jumps into `ffi_call_i386`.

`ffi_closure_inner` reverses this process. It reconstructs `avalue[]` from saved registers and incoming stack bytes, invokes the user callback, and returns a combined "return kind plus stack-pop count" word for stdcall-like conventions. Trampoline preparation either patches a tiny dynamic code stub or, when static trampolines are present, stores parameters into the shared trampoline manager.

## Dependencies
- Built only on `__i386__` or `_M_IX86`.
- Includes `ffi.h`, `ffi_common.h`, `<tramp.h>`, and `internal.h`.
- Calls assembly helpers in `sysv.S`/`sysv_intel.S`: `ffi_call_i386`, closure entry points, and raw closure stubs.
- Integrates with `tramp.c` through `ffi_tramp_is_present`/`ffi_tramp_set_parms` when static trampolines are enabled.

## Integration points
This is the main control layer for 32-bit x86. `x86/ffitarget.h` defines ABI enum values and trampoline size; `internal.h` defines the return encoding shared with assembly; `sysv.S` or `sysv_intel.S` performs the actual register and stack manipulation. Go closures and the native raw API are implemented as optional extensions on top of the same machinery.

## Risks
The file carries a large compatibility surface: multiple ABIs, special handling for Darwin/Win32 small-struct returns, reverse-growing argument orders, and raw closures with type restrictions. The hidden structure-return pointer logic is especially easy to break because it interacts with both register allocation and stack-pop semantics.

## Test/build signals
Signals include compile-time architecture guards, successful linkage against the correct assembly flavor, and architecture-specific tests for call conventions, struct returns, closures, Go closures, and raw closures. The static trampoline path also depends on end-to-end closure tests because the dynamic and static setups diverge late in `ffi_prep_closure_loc`.
