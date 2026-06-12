# Research: sources/gcc/gcc/config/sparc/openbsd64.h

## Purpose
This header configures the SPARC64 OpenBSD target, defining its ABI defaults, builtins, assembler and linker specs, and startup/endfile selection.

## Important APIs/Data Structures
- Target defaults `TARGET_DEFAULT`, `SPARC_DEFAULT_CMODEL`, and `SPARC_LONG_DOUBLE_TYPE_SIZE`.
- OS builtin hook `TARGET_OS_CPP_BUILTINS`.
- Spec overrides `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC`.
- ABI type settings `WCHAR_TYPE` and `WCHAR_TYPE_SIZE`.

## Control Flow
The header statically selects a 64-bit v9 configuration with stack bias and hard quad enabled, publishes OpenBSD and SPARC64 predefined macros, configures assembler PIC flags, and composes link/startup behavior around OpenBSD's `__start`, dynamic linker, and `crt0`/`crtbegin` objects.

## Dependencies
It depends on the base SPARC backend and OpenBSD runtime conventions, including startup object names and `/usr/libexec/ld.so`.

## Integration Points
This is the OpenBSD OS overlay for SPARC64. It supplies the driver and ABI policy that the generic SPARC backend uses when targeting OpenBSD.

## Risks
Because it fixes a 64-bit ABI and startup/link contract, incorrect defaults would quickly cause incompatible binaries or link failures. The `HARD_QUAD` default is explicitly called out as questionable in comments, indicating historical uncertainty.

## Test/Build Signals
Signals include predefined macro tests, expected startup/endfile object selection, correct dynamic linker injection, and ABI checks for `wchar_t` and `long double`.
