# Research: sources/gcc/gcc/m2/mc-boot-ch/m2rts.h
## Purpose
This header publishes the bootstrap C interface to the Modula-2 runtime system module `M2RTS`.

## Important APIs/Data Structures
It defines callback typedefs `proc_con` and `proc_dep`, the convenience macro `M2RTS_RegisterModule_Cstr`, and declarations for `M2RTS_RequestDependant`, `M2RTS_RegisterModule`, `_M2_M2RTS_init`, `M2RTS_ConstructModules`, `M2RTS_Terminate`, `M2RTS_DeconstructModules`, and `M2RTS_Halt`.

## Control Flow
There is no executable logic beyond the registration macro, which casts string literals or constant pointers to the `void *` ABI expected by `M2RTS_RegisterModule`.

## Dependencies
The header is otherwise self-contained and only relies on C++ support for `const_cast` in the macro spelling used here.

## Integration Points
Many generated modules use this interface to register init/fini hooks and dependency callbacks. `Gm2rtsdummy.cc` exists specifically to satisfy one part of this interface during bootstrap/linking.

## Risks
The API is intentionally typeless for module names and library names, which shifts correctness to callers. The macro casts away constness, so misuse is easy if downstream code later assumes mutability.

## Test/Build Signals
The file advertises itself as runtime ABI, not implementation. The `__attribute__((noreturn))` annotation on `M2RTS_Halt` is one of the few build-time correctness signals present.
