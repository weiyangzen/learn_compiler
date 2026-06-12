# Research: sources/gcc/gcc/config/i386/cygwin-w64.h

## Purpose
Adds 64-bit-aware Cygwin multilib configuration on top of the shared Windows target layer, especially for assembler mode selection, entry points, linking, and ABI-sized types.

## Important APIs/Data Structures
- `ASM_SPEC`
- `SUB_LINK_SPEC`, `SUB_LINK_ENTRY`
- `MULTILIB_DEFAULTS`
- Overridden `LONG_TYPE_SIZE`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `LIBGCC_SONAME`

## Control Flow
The file is declarative. GCC driver/spec logic expands its strings to choose 32-bit versus 64-bit assembler flags, PE format, DLL entry point, and default library names.

## Dependencies
Depends on `cygming.h`/`cygwin.h`-style Windows target infrastructure and spec expansion support.

## Integration Points
This header is the Cygwin-specific bridge for x86_64-capable toolchains, aligning link behavior and builtin type sizes with the 64-bit Cygwin ABI while preserving `-m32` multilib support.

## Risks
Mode-selection spec strings are easy to break and highly visible. Type-size overrides are also ABI-critical; incorrect `long` sizing would affect headers and code generation broadly.

## Test/Build Signals
Driver tests should verify `-m32` and `-m64` produce the intended assembler/linker flags and DLL entry points. ABI tests should confirm `sizeof(long)` and related typedefs match expectations.
