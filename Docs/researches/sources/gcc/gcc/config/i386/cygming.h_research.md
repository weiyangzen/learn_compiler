# Research: sources/gcc/gcc/config/i386/cygming.h

## Purpose
Provides the core Windows PE/COFF target configuration shared by Cygwin/MinGW-like x86 targets. It controls ABI defaults, debug/unwind behavior, preprocessor builtins, assembly syntax, section naming, symbol decoration, stack probing, DLL import/export handling, and resource-file driver integration.

## Important APIs/Data Structures
- Target hooks/macros such as `TARGET_SEH`, `TARGET_ASM_UNWIND_EMIT`, `SUBTARGET_ENCODE_SECTION_INFO`
- Spec/config macros including `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_OVERRIDE_OPTIONS`, `TARGET_SUBTARGET_DEFAULT`
- PE/COFF emission helpers like `ASM_OUTPUT_DWARF_OFFSET`, `ASM_DECLARE_FUNCTION_NAME`, `ASM_OUTPUT_LABELREF`
- Resource-driver integration via `EXTRA_DEFAULT_COMPILERS` and `WINDRES_FORMAT_SPEC`

## Control Flow
This file is declarative but heavily controls backend and driver flow through hook macros. GCC expands these definitions during preprocessing, option handling, assembly emission, debug-frame generation, function prologue/epilogue handling, and external tool dispatch. Inclusion order matters because it overrides many generic i386 defaults.

## Dependencies
Depends on the i386 backend, PE/COFF support routines such as `mingw_pe_*` and `i386_pe_*`, spec-string expansion in the driver, unwind/debug infrastructure, and generic assembly-output helpers.

## Integration Points
It is the central integration layer between GCC's generic i386 machinery and Windows object-format/runtime conventions. Cygwin and MinGW subtargets build on top of it, and `driver-mingw32.cc` complements its resource/globbing assumptions.

## Risks
This header is high-impact: wrong symbol decoration, unwind metadata, or spec strings can break entire toolchains. It also mixes 32-bit and 64-bit behavior in many macros, so regressions can be mode-specific and subtle.

## Test/Build Signals
Signals include driver spec tests, PE/COFF assembly emission tests, SEH and DWARF unwind tests, DLL import/export behavior checks, and driver tests for `.rc` handling through `windres`.
