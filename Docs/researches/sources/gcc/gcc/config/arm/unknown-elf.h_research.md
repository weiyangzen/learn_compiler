# Research: sources/gcc/gcc/config/arm/unknown-elf.h

## Purpose
This header provides the fallback ARM ELF configuration for non-Linux systems. It defines generic startup/end files, enables init/fini awareness for newlib-style runtimes, chooses DWARF2 debugging, and customizes BSS/local allocation emission.

## Important APIs/data structures
- Default/spec macros: `TARGET_DEFAULT`, `UNKNOWN_ELF_STARTFILE_SPEC`, `STARTFILE_SPEC`, `UNKNOWN_ELF_ENDFILE_SPEC`, `ENDFILE_SPEC`, `SUBTARGET_CPP_SPEC`, `PREFERRED_DEBUGGING_TYPE`.
- Section helper: `IN_NAMED_SECTION_P`.
- Assembly output hooks: `ASM_OUTPUT_ALIGNED_BSS`, `ASM_OUTPUT_ALIGNED_DECL_LOCAL`.
- Link policy: `LINK_GCC_C_SEQUENCE_SPEC`.

## Control flow
- Defaults to software floating point unless overridden elsewhere.
- Emits `__USES_INITFINI__` so startup code can decide whether to call `_init` and `_fini`.
- For aligned BSS/local emission, chooses either a named section or the generic `.bss`, aligns, emits labels/names, and reserves storage.
- Forces start/end-group around libgcc/libatomic/libc sequencing because libgcc division helpers may pull in unwind and libc pieces.

## Dependencies
- Depends on ELF base hooks such as `switch_to_section`, `get_named_section`, `ASM_DECLARE_OBJECT_NAME`, and `bss_section`.
- Assumes a runtime like newlib with `crt0`, `crti`, `crtbegin`, `crtend`, and `crtn`.

## Integration points
- Fallback driver spec layer for bare-metal or otherwise non-Linux ARM ELF targets.
- Backend assembly emission for zero-initialized global and local storage.
- Runtime startup integration with init/fini handling.

## Risks
- The custom BSS/local emission macros are easy places for section/alignment bugs.
- The link-sequencing comment describes a real circular dependency hazard; changing that grouping can break bare-metal/newlib links.
- As a fallback header, it is often extended elsewhere, so include order matters.

## Test/build signals
- Link tests should validate startup/end files and group sequencing.
- Assembly output tests should inspect `.bss`/named-section alignment and `.size` emission.
- Bare-metal/newlib builds are the most relevant integration signal.
