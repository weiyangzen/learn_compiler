# Research: sources/gcc/gcc/config/i386/djgpp.cc

## Purpose
Implements a few DJGPP-specific backend helpers: named-section emission and temporary suppression/restoration of debug info around early LTO output.

## Important APIs/Data Structures
- `i386_djgpp_asm_named_section`
- `i386_djgpp_asm_lto_start`
- `i386_djgpp_asm_lto_end`
- Static state `saved_debug_info_level`

## Control Flow
`i386_djgpp_asm_named_section` translates generic section flags into a compact flag string and emits a `.section` directive, adding a `0` flag for LTO sections to force 1-byte alignment. `i386_djgpp_asm_lto_start` saves the current debug-info level and disables debug info; `i386_djgpp_asm_lto_end` restores it.

## Dependencies
Depends on GCC backend globals like `asm_out_file` and `debug_info_level`, section flag constants, and `LTO_SECTION_NAME_PREFIX` from LTO support headers.

## Integration Points
These functions are referenced from `djgpp.h` target hook macros. They connect the generic i386 backend and LTO machinery to DJGPP/COFF-specific section and debug limitations.

## Risks
The LTO debug suppression is explicitly a workaround, so changes in LTO or COFF support could invalidate it. Section flag-string formatting is also target-toolchain sensitive.

## Test/Build Signals
Assembly tests should inspect emitted section directives, especially for LTO sections. LTO build tests on DJGPP are the main signal that the debug-info save/restore workaround still holds.
