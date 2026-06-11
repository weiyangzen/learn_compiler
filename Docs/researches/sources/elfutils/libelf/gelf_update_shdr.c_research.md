# Research: sources/elfutils/libelf/gelf_update_shdr.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_shdr.c`
Writes a generic section header back into an `Elf_Scn`. It write-locks the owning ELF, lazily acquires a mutable class-specific header if necessary, checks all widened 64-bit fields fit for 32-bit objects, copies fields, and marks `scn->shdr_flags` dirty. Integration role is section-metadata editing; study it with `gelf_getshdr` to see the symmetric widen/narrow pair.
