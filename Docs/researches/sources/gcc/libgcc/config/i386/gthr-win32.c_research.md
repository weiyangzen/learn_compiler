# Research: sources/gcc/libgcc/config/i386/gthr-win32.c

## Purpose
Instantiates the out-of-line core Win32 gthread helpers by remapping the inline names from `gthr-win32.h` to concrete `__gthr_win32_*` symbols.

## Important APIs/Data Structures
- Macro aliases rename public gthread helpers to implementation symbols before including the header.
- Type-size assertions verify GCC stand-in Win32 types match the SDK.

## Control Flow
The file does almost all of its work through preprocessing: it defines the alias macros, includes `gthr-win32.h`, and thereby materializes one compiled copy of the generic TLS, mutex, yield, and detach/equality helpers.

## Dependencies
Depends on `gthr-win32.h` and on the Win32 SDK types its local stand-ins must match.

## Integration Points
It provides the shared implementation object that avoids emitting duplicate inline copies throughout the runtime libraries.

## Risks
Name-remapping drift is the main risk; a header change can silently stop instantiating or rename a helper here.

## Test/Build Signals
Build signal is the expected exported `__gthr_win32_*` symbols and passing size assertions. Runtime signal is inherited from the behaviors implemented through the header.
