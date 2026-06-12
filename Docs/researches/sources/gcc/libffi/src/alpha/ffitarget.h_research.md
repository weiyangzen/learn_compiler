# Research: sources/gcc/libffi/src/alpha/ffitarget.h

## Purpose
This header defines libffi's public Alpha target configuration. It tells the generic API layer which ABI enum exists, what `ffi_arg` looks like, and whether closures, Go closures, and target-specific stack allocation rules are supported.

## Important APIs/Data Structures
Important definitions are `ffi_arg`, `ffi_sarg`, enum `ffi_abi` with `FFI_OSF`, `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`, `FFI_TARGET_HAS_COMPLEX_TYPE`, `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, and `FFI_NATIVE_RAW_API`.

## Control Flow
This file is declarative. It establishes the Alpha ABI as `FFI_OSF` and advertises closure and complex-type support to the generic libffi core at compile time.

## Dependencies
It depends on inclusion through `ffi.h` and is selected by configure as the installed `ffitarget.h` when the target backend is Alpha. It is consumed by `src/alpha/ffi.c` and `src/alpha/osf.S`.

## Integration Points
The stack-space-allocation flag matches how the Alpha backend sizes outbound frames in `ffi_prep_cif_machdep`. Closure and trampoline-size constants must align with the trampoline bytes written in `src/alpha/ffi.c`.

## Risks
Although small, this file is the public configuration boundary for Alpha, so incorrect ABI or closure constants would miscompile all callers. The `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION` flag also signals that generic assumptions about frame sizing do not apply.

## Test/Build Signals
Build success requires this header to match the Alpha backend implementation and public `ffi.h` generation. Runtime validation needs Alpha tests that cover closures, complex numbers, and stack-sized calls.
