# Research: sources/gcc/libffi/src/frv/ffitarget.h

## Purpose
Defines FR-V-specific libffi ABI metadata, scalar argument types, and closure/trampoline configuration used by the C and assembly runtime.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: FR-V word-sized argument carrier types.
- `enum ffi_abi`: exposes `FFI_EABI` as the only supported calling convention and default ABI.
- `FFI_CLOSURES`, `FFI_NATIVE_RAW_API`, `FFI_TRAMPOLINE_SIZE`: feature and trampoline-size switches.

## Control flow
There is no executable logic here. The header shapes compile-time behavior: `ffi_call` dispatches on `FFI_EABI`, and closure code sizes its trampoline according to FDPIC vs non-FDPIC configuration.

## Dependencies
Requires inclusion through `ffi.h`; direct inclusion is rejected. Uses `__FRV_FDPIC__` to choose between 8-instruction and 5-instruction trampolines.

## Integration points
Consumed by `sources/gcc/libffi/src/frv/ffi.c` and the matching assembly code through `ffi.h`. The trampoline size macro must match the instruction sequence emitted in closure setup.

## Risks
If `FFI_TRAMPOLINE_SIZE` diverges from the actual emitted trampoline length, cache flushing and executable mapping will be wrong. The header advertises closures even though correctness depends on very target-specific trampoline encoding.

## Test/build signals
Build-time gating is simple: the compiler must target FR-V and include this header through libffi’s public interface. No runtime checks exist here beyond the inclusion guard.
