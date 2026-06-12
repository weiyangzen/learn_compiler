# Research: sources/gcc/gcc/m2/mc-boot-ch/GSysExceptions.h

## Purpose
Generated C header declaring the callback wrapper type and initialization entry point used to connect Modula-2 exception procedures to the low-level signal bridge.

## Important APIs/Data Structures
Defines `SysExceptions_PROCEXCEPTION_t` as `void (*)(void *)`, wraps it in `struct SysExceptions_PROCEXCEPTION_p`, aliases that struct as `SysExceptions_PROCEXCEPTION`, and declares `SysExceptions_InitExceptionHandlers(...)` with one callback argument per exception category.

## Control Flow
The header itself has no control flow. Its shape implies a one-time registration step where the runtime hands a full callback table to the implementation.

## Dependencies
Depends on `config.h`, `system.h`, C/C++ linkage guards, generic `PROC` definitions, and inclusion of [GSYSTEM.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/mc-boot-ch/GSYSTEM.h). It must match the calling expectations in `GSysExceptions.c`.

## Integration Points
This is the generated contract used when compiling the bootstrap/runtime in `MC_M2` mode so Modula-2 procedure values can cross into C as structured callback wrappers.

## Risks
The generated wrapper adds one more ABI layer that must stay synchronized with the implementation. Any mismatch in callback count or ordering would compile cleanly in some cases but dispatch the wrong handler at runtime.

## Test/Build Signals
Build signal is successful inclusion from C/C++ and successful linkage against `SysExceptions_InitExceptionHandlers`. Runtime validation should register distinct test callbacks and verify signal-to-callback ordering matches the declaration order.
