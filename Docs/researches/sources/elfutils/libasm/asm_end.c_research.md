# Research: sources/elfutils/libasm/asm_end.c

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/asm_end.c`
Purpose: finalizes a libasm context by materializing ELF sections/symbol tables/groups or flushing text output, then renaming the temp file into place. Important symbols: `binary_end`, `text_end`, `asm_end`, `free_section`, `__libasm_finictx`; ELF section/symbol construction including `.symtab`, `.strtab`, `.shstrtab`, and optional `SHT_SYMTAB_SHNDX`. Dependencies: `libasmP.h`, `libelf`, `dwelf_strtab`, filesystem APIs (`fchmod`, `rename`). Integration role: the main object-file serialization pipeline for libasm. Risks/study notes: this is the most ABI-sensitive code in libasm; it handles extended section indices and group headers manually. `free_section` appears suspicious for circular content lists because the `while (data != scnp->content)` loop starts at `data == scnp->content`, which would only free the head block and leak later blocks.
