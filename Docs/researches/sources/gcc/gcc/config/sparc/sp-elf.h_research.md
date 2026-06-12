# Research: sources/gcc/gcc/config/sparc/sp-elf.h

## Purpose
This header configures GCC for 32-bit embedded SPARC ELF environments.

## Important APIs/Data Structures
- Spec overrides `ASM_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC`.
- Label helpers `LOCAL_LABEL_PREFIX` and `ASM_GENERATE_INTERNAL_LABEL`.
- ABI overrides `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, and `SPARC_LONG_DOUBLE_TYPE_SIZE`.
- Removal of ctor/dtor section overrides to keep GNU ld `init_priority` support.

## Control Flow
The header steers driver expansion toward a simple embedded link model: always use `crt0/crti/crtbegin`, add `crtfastmath` when relevant, and suppress default target libraries. It also trims assembler behavior to PIC plus CPU flags and resets ABI type choices away from inherited Solaris defaults.

## Dependencies
It depends on the base SPARC backend and on an embedded ELF runtime providing the named startup objects. The comments show that some inherited defaults are intentionally corrected locally.

## Integration Points
This is the embedded 32-bit ELF OS/environment overlay for SPARC, parallel to `sp64-elf.h` for 64-bit embedded ELF.

## Risks
The file is small but explicitly overrides inherited ABI types with comments noting uncertainty, which suggests historical compromise. Those choices can affect source compatibility and binary interfaces in embedded ecosystems.

## Test/Build Signals
Key signals are correct startup object selection, absence of unwanted default libraries, and ABI checks for `wchar_t` and `long double` on embedded SPARC ELF builds.
