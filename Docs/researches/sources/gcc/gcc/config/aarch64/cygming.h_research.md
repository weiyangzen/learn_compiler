# Research: sources/gcc/gcc/config/aarch64/cygming.h

## Purpose
Defines the AArch64 Windows/Cygwin/MinGW target customizations for GCC. It adjusts debugging, PE/COFF assembly behavior, builtin predefines, data-model details, DLL import/export handling, and resource-file integration.

## Important APIs/Data Structures
Important interfaces are the many target macros: `TARGET_OS_CPP_BUILTINS`, `TARGET_ASM_NAMED_SECTION`, `TARGET_ENCODE_SECTION_INFO`, `ASM_OUTPUT_DWARF_OFFSET`, `ASM_DECLARE_OBJECT_NAME`, `ASM_DECLARE_FUNCTION_NAME`, symbol-flag helpers for DLL import/export, `SUBTARGET_ATTRIBUTE_TABLE`, and `EXTRA_DEFAULT_COMPILERS` for `.rc` support.

## Control Flow
There is no runtime algorithm, but many macros expand to conditional assembly or builtin-definition logic. The major control points are preprocessor overrides of generic AArch64 hooks and inline macro bodies that select PE/COFF-appropriate output behavior.

## Dependencies
Depends on GCC's Windows PE support helpers such as `mingw_pe_*`, target hook macro conventions, tree/RTL helper macros, and the assembler/linker model expected by MinGW-style AArch64 Windows builds.

## Integration Points
This header is consumed by the AArch64 Windows target configuration. It integrates code generation, assembler emission, debug-info handling, attribute parsing (`selectany`, `ms_abi`), and driver-level resource compilation.

## Risks
The file is dense with target-hook overrides, so small macro mistakes can have broad effects across debug info, symbol visibility, section layout, or front-end predefined macros. The commented `.res` handling note also shows that driver behavior is constrained by real compatibility regressions.

## Test/Build Signals
Signals come from Windows-target compiler tests: predefines, DLL import/export handling, PE/COFF assembly output, DWARF relocation formatting, resource compilation, and LTO edge cases. Because everything is macro-configured, integration failures usually surface as target-specific compile or link regressions.
