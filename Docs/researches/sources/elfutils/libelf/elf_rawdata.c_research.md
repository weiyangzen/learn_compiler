# Research: sources/elfutils/libelf/elf_rawdata.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_rawdata.c`
- Purpose: returns the raw on-file bytes for a section, without struct conversion.
- Important symbols: `elf_rawdata`; rejects non-file-backed appended data and only permits the initial file-originating payload.
- Dependencies/integration: delegates lazy loading to `__libelf_set_rawdata`; exported via `INTDEF`.
- Risks/study notes: once a section’s data state has been replaced by user-created data blocks, raw access is intentionally treated as a mismatch.
