# Research: sources/gcc/gcc/config/i386/djgpp.h

## Purpose
Defines the DJGPP/MS-DOS i386 target configuration, covering debug format defaults, section syntax, predefines, link/startup specs, alignment behavior, weak symbols, PIC handling, type sizes, and hooks into the helper functions in `djgpp.cc`.

## Important APIs/Data Structures
- Target macros such as `TARGET_OS_CPP_BUILTINS`, `CPP_SPEC`, `POST_LINK_SPEC`, `STARTFILE_SPEC`
- Section/output hooks `TARGET_ASM_NAMED_SECTION`, `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_ALIGNED_BSS`
- Option handling `SUBTARGET_OVERRIDE_OPTIONS`
- Hook prototypes for `i386_djgpp_asm_named_section`, `i386_djgpp_asm_lto_start`, `i386_djgpp_asm_lto_end`

## Control Flow
The file is declarative but controls many backend phases through hook macros. A notable control path is `SUBTARGET_OVERRIDE_OPTIONS`, which strips unsupported PIC options and forces DWARF2 unless the user explicitly set another version.

## Dependencies
Depends on generic i386 backend code, DJGPP-specific helper functions from `djgpp.cc`, GCC spec processing, and COFF/LTO infrastructure.

## Integration Points
This header is the main target-configuration bridge for DJGPP. It wires in the helper functions from `djgpp.cc`, sets the ABI-facing builtin environment, and tailors assembler/link behavior to the DOS toolchain.

## Risks
Spec strings and option overrides are brittle. Silently ignoring `-fPIC` is intentional but user-visible. The LTO debug workaround and DWARF version forcing reflect target limitations that can regress if assumptions drift.

## Test/Build Signals
Driver tests should inspect predefined macros and startup/link specs. Compile tests should confirm `-fPIC` diagnostics and DWARF-version defaults. DJGPP LTO builds are a high-value integration signal.
