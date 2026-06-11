# Research: sources/elfutils/libelf/elf32_getchdr.h

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_getchdr.h`
Purpose: template implementation for retrieving a section compression header (`Elf{32,64}_Chdr`) from a section.

Important symbols/configuration:
- Macro machinery chooses function names and linkage based on `ELF_WRLOCK_HELD`.
- Core function calls `getshdr`, validates section constraints, fetches first data block, and returns `d_buf` cast to `ElfW2(...,Chdr) *`.
- Validation rules:
  - reject `SHF_ALLOC`
  - reject `SHT_NULL` and `SHT_NOBITS`
  - require `SHF_COMPRESSED`
  - require data size at least `sizeof(Chdr)` and non-null buffer

Dependencies:
- Depends on companion `getshdr` and `elf_getdata` variants emitted by other libelf code.
- Uses internal error codes: `ELF_E_INVALID_SECTION_FLAGS`, `ELF_E_INVALID_SECTION_TYPE`, `ELF_E_NOT_COMPRESSED`, `ELF_E_INVALID_DATA`.

Integration role:
- Shared implementation for public and internal compression-header access.
- Assumes `elf_getdata` normalizes byte order so callers can read fields directly.

Risks:
- The comment and check are slightly inconsistent: it says “Must have SHF_COMPRESSED flag set. Allocated or no bits sections can never be compressed,” but the first branch reports invalid flags specifically for `SHF_ALLOC`, not missing compression.
- Returns a pointer into section data storage; callers must not outlive or corrupt the underlying `Elf_Data`.
- No deeper validation of compression payload contents beyond header presence.

Study notes:
- This is a good example of libelf’s lock-aware templating pattern.
- The function is a typed view over already-loaded section data, not a decompressor.
