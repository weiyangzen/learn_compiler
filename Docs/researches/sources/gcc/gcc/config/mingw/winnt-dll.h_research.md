# Research: sources/gcc/gcc/config/mingw/winnt-dll.h

## Purpose
This header exposes the MinGW PE/COFF dllimport/refptr legalization helpers to the rest of the compiler when not building target runtime code.

## Important APIs/Data Structures
- Declares `is_imported_p(rtx)`.
- Declares `ix86_GOT_alias_set()` and `mingw_GOT_alias_set()`.
- Declares `legitimize_pe_coff_symbol(rtx addr, bool inreg)`.
- Uses the usual `USED_FOR_TARGET` guard to keep host-side compiler declarations separate from target runtime builds.

## Control Flow
The header itself is declarative. Other backend code includes it to access the helper functions implemented in `winnt-dll.cc` and, for x86-specific GOT aliasing, elsewhere.

## Dependencies
- Depends on GCC types such as `rtx` and `alias_set_type`.
- Couples consumers to the MinGW PE/COFF legalization implementation.

## Integration Points
- Serves as the interface boundary between general backend code and MinGW-specific symbol-legitimization logic.

## Risks
- The declarations are small but ABI-sensitive; signature drift from the implementation would break target builds.
- The presence of both `ix86_GOT_alias_set` and `mingw_GOT_alias_set` indicates layered ownership that must stay consistent.

## Test/Build Signals
The main signal is clean target compilation and linkage of backend files that call these helpers.
