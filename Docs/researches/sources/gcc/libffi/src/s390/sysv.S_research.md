# Research: sources/gcc/libffi/src/s390/sysv.S

## Purpose
This assembly file implements the S/390 call bridge, ordinary closure entry, Go closure entry, and the optional static trampoline table for both 31-bit and 64-bit variants.

## Important APIs/data structures
- Entry points:
  - `ffi_call_SYSV`
  - `ffi_closure_SYSV`
  - `ffi_go_closure_SYSV`
  - `trampoline_code_table` when static trampolines are enabled
- Return dispatch table `.Ltable` keyed by `FFI390_RET_*`.
- External helper: `ffi_closure_helper_SYSV`.

## Control flow
For both 31-bit and 64-bit modes, `ffi_call_SYSV` receives a prepared frame pointer, return-class code, return buffer address, target function pointer, and closure/static-chain value. It saves nonvolatile registers, installs the frame pointer, stores the closure into the static-chain register, computes a return-address target inside `.Ltable`, reloads outgoing GPR and FPR arguments from the prepared frame, and branches to the foreign function. When that function returns, execution lands in the selected `.Ltable` slot, which stores the ABI-visible return registers into the caller-provided result buffer and then restores the saved state.

`ffi_closure_SYSV` and `ffi_go_closure_SYSV` begin by saving incoming argument registers, loading closure metadata (`cif`, callback, and user data or closure pointer), creating a helper frame, saving incoming FP arguments, and passing pointers to the saved GPR block, saved FPR block, and overflow region into `ffi_closure_helper_SYSV`. After the helper returns, the assembly restores the appropriate return registers from the saved frame and returns to the original caller.

The static trampoline table emits repeated tiny stubs that load a two-word parameter block into volatile registers and branch to the requested target code.

## Dependencies
- `fficonfig.h`, `ffi.h`, local `internal.h`.
- S/390 backend conventions from `ffi.c`.
- Optional static-trampoline support.

## Integration points
- The `.Ltable` ordering must match the constants in `s390/internal.h`.
- The helper frame layout and saved-register offsets must match `struct call_frame` and the closure helper's expectations.
- Go closures use a different field layout from ordinary closures but share the same helper routine.

## Risks
- The return dispatch mechanism is table-index based, so constant drift between C and assembly is catastrophic.
- Separate 31-bit and 64-bit halves mean fixes must usually be applied twice.
- The trampoline table assumes `%r0` and `%r1` are safely volatile, which is ABI-correct but easy to overlook if reused elsewhere.

## Test/build signals
- The file contains complete dual implementations for non-`s390x` and `s390x`.
- CFI metadata is present around the closure paths.
- Static trampoline support is explicit and bounded by `FFI390_TRAMP_*` constants.
