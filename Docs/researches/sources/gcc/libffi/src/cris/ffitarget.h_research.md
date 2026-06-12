# Research: sources/gcc/libffi/src/cris/ffitarget.h

## Purpose
This header defines the CRIS target contract for libffi. It fixes the CRIS ABI enum, scalar argument types, and closure/trampoline sizing constants that both C and assembly code rely on.

## Important APIs/Data Structures
- `typedef unsigned long ffi_arg;`
- `typedef signed long ffi_sarg;`
- `enum ffi_abi { FFI_FIRST_ABI, FFI_SYSV, FFI_LAST_ABI, FFI_DEFAULT_ABI = FFI_SYSV }`
- Closure constants:
  - `FFI_CLOSURES`
  - `FFI_CRIS_TRAMPOLINE_CODE_PART_SIZE`
  - `FFI_CRIS_TRAMPOLINE_DATA_PART_SIZE`
  - `FFI_TRAMPOLINE_SIZE`
  - `FFI_NATIVE_RAW_API`

## Control Flow
- There is no runtime control flow here; the header influences compilation paths.
- `LIBFFI_ASM` gates out C typedefs so the same header can be included from assembly.
- `LIBFFI_H` enforcement prevents direct inclusion and ensures the public `ffi.h` wrapper supplies the right surrounding definitions.

## Dependencies
- Consumed through `ffi.h`.
- Used by both CRIS C sources and `sources/gcc/libffi/src/cris/sysv.S`.

## Integration Points
- `ffi.c` uses `ffi_abi`, `ffi_arg`, and the trampoline constants when computing call behavior and patching closure stubs.
- `sysv.S` uses the same constants to size and describe the trampoline template.
- The global libffi build depends on all target headers matching the generic `ffi_cif` and closure layout expectations.

## Risks
- The trampoline sizes are hard ABI facts. If they diverge from the real template in `sysv.S`, closure patching will overwrite the wrong bytes.
- The ABI enum order must remain consistent with generic libffi range checks such as `abi > FFI_FIRST_ABI && abi < FFI_LAST_ABI`.
- `ffi_arg` width is assumed to match CRIS calling convention expectations; changing it would cascade into stack marshaling and return handling bugs.

## Test/Build Signals
- The `#error` guard catches incorrect inclusion style at compile time.
- There are no runtime tests in the file; the main signal is whether CRIS call/closure code compiles and whether trampoline offsets match the assembly implementation.
