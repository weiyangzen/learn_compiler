# Research: sources/gcc/gcc/config/sparc/sp64-elf.h

## Purpose
This header configures GCC for 64-bit SPARC embedded ELF targets.

## Important APIs/Data Structures
- Default-mode macros `TARGET_DEFAULT` and `SPARC_DEFAULT_CMODEL`.
- Spec overrides `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC`.
- Assembly label helper macros `LOCAL_LABEL_PREFIX` and `ASM_GENERATE_INTERNAL_LABEL`.
- ABI type overrides `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, and `SPARC_LONG_DOUBLE_TYPE_SIZE`.

## Control Flow
The file fixes a 64-bit v9 embedded configuration, uses a minimal verbose `LINK_SPEC`, selects embedded startup/end objects, and otherwise keeps library handling close to the base default. It also adjusts assembler flags and internal-label formatting for the embedded ELF environment.

## Dependencies
It depends on the SPARC base target and an embedded runtime that provides `crt0`, `crti`, `crtbegin`, `crtend`, and `crtn`.

## Integration Points
This is the embedded 64-bit counterpart to `sp-elf.h`, supplying ABI and driver policy while leaving instruction generation to the generic SPARC backend.

## Risks
The comments explicitly question some inherited or forced ABI choices, especially `wchar_t`, which indicates compatibility compromises. Since embedded environments vary, startup object or ABI mismatches can be subtle.

## Test/Build Signals
Validation comes from successful 64-bit embedded SPARC links, correct startup/endfile sequencing, and ABI checks for wide-char and long-double sizes.
