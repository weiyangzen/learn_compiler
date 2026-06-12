# Research: sources/gcc/libffi/src/x86/win64.S

## Purpose
This file is the GNU-assembler implementation of the Win64 libffi backend. It performs the actual Microsoft x64 ABI call sequence, decodes return values, and captures closure arguments into a frame consumable by `ffi_closure_win64_inner`.

## Important APIs/data structures
- `ffi_call_win64`: low-level call stub used by `x86/ffiw64.c`.
- `ffi_closure_win64` and `ffi_go_closure_win64`: closure entry points.
- Optional static-trampoline alternate entry: `ffi_closure_win64_alt`.
- Return jump table keyed by Win64/GNUW64 `cif->flags`, including small-struct forms.

## Control flow
`ffi_call_win64` installs the caller-provided `win64_call_frame` as the active frame, switches `%rsp` to the prepared argument slots, mirrors the first four slots into both integer and XMM argument registers as required by the ABI, calls the target, and then dispatches through a compact jump table to store the result into the user buffer.

`ffi_closure_win64` and `ffi_go_closure_win64` first spill the incoming integer home-space arguments back onto the stack, then gather CIF/fun/user-data either from the trampoline payload or directly from the Go closure object. They allocate a local frame, spill `%xmm0`-`%xmm3`, call `ffi_closure_win64_inner`, and finally reload both `%rax` and `%xmm0` from the buffered return slot so either integer or floating return conventions are satisfied.

## Dependencies
- Includes `<fficonfig.h>`, `<ffi.h>`, `<ffi_cfi.h>`, and `asmnames.h`.
- Paired with `x86/ffiw64.c` for frame layout and flag meanings.
- Uses `abort` as a guard for impossible return kinds like unsupported complex returns.

## Integration points
`x86/ffiw64.c` prepares the stack slots and `win64_call_frame` this file consumes. The optional `ffi_closure_win64_alt` path is used by the generic static trampoline manager when a closure uses a shared executable trampoline rather than a dynamic one.

## Risks
The Win64 ABI requires exact treatment of the first four argument slots as both GPR and XMM register sources, so mistakes here can be type-dependent and hard to diagnose. The closure path also assumes the trampoline payload layout matches `FFI_TRAMPOLINE_SIZE` and the dynamic stub emitted by `ffiw64.c`.

## Test/build signals
Signals include successful assembly with SEH/CFI metadata and passing Win64 tests for integer, floating, small-struct, indirect-struct, and closure returns. Static trampoline tests are also important because `ffi_closure_win64_alt` has a distinct stack-restoration entry path.
