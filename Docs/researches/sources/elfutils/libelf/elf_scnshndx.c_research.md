# Research: sources/elfutils/libelf/elf_scnshndx.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_scnshndx.c`
- Purpose: finds the `SHT_SYMTAB_SHNDX` companion section for a `SHT_SYMTAB`.
- Important symbols: `elf_scnshndx`; first scans forward from the symtab section, then falls back to a full scan from the beginning.
- Dependencies/integration: uses `gelf_getshdr` and `elf_nextscn`; matches by `sh_type == SHT_SYMTAB_SHNDX` and `sh_link == scnndx`.
- Risks/study notes: returns `0` when not found and `-1` on error, so callers must distinguish those outcomes.
