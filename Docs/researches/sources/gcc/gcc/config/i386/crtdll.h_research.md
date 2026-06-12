# Research: sources/gcc/gcc/config/i386/crtdll.h

## Purpose
Specializes the Windows i386 target configuration for environments using `CRTDLL.DLL` instead of the more common MSVCRT-based runtime.

## Important APIs/Data Structures
- `EXTRA_OS_CPP_BUILTINS`
- `LIBGCC_SPEC`
- `STARTFILE_SPEC`
- Predefined macros like `__CRTDLL__`, `__MINGW32__`, `_WIN32`

## Control Flow
There are no functions; GCC driver/spec processing expands these macros while building command lines and predefined macro sets. The header overrides prior defaults with CRTDLL-specific library and startup-file choices.

## Dependencies
Depends on generic Windows i386 target infrastructure and GCC spec-string processing.

## Integration Points
This file plugs into MinGW-style target configuration, changing both preprocessor identity and link-time runtime selection.

## Risks
The header hardcodes a legacy runtime choice, so wrong use would yield incompatible startup objects or libraries. Spec strings are brittle and can break linking with small formatting errors.

## Test/Build Signals
Driver tests should confirm predefined macros and the resulting link line. Link tests should verify the expected CRT startup objects and `-lcrtdll` usage.
