# Research: sources/elfutils/libelf/gelf.h

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf.h`
Public generic-ELF API header. It aliases all `GElf_*` scalar and struct types to the 64-bit variants, defines generic extraction macros like `GELF_ST_*`, `GELF_R_*`, `GELF_M_*`, and declares the class-independent `gelf_*` accessor/update/translation APIs. Integration role is ABI surface: generic callers work through this layer while implementation dispatches to 32/64-bit backends; study note is that “generic” really means “widened to 64-bit”, so down-conversion checks happen in the implementation.
