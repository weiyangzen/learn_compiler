# Research: sources/bpf-next/tools/objtool/include/objtool/special.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/special.h`
- Purpose: abstraction for runtime-patchable “special” sections such as alternatives, jump tables, and exception tables.
- Important symbols: `struct special_alt`, `special_get_alts()`, arch hooks for alternative relocation/switch-table/feature naming.
- Dependencies: `objtool/check.h`, `objtool/elf.h`, arch-specific support.
- Integration role: parsed special-section metadata feeds analysis and livepatch extraction logic.
- Risks/study notes: `key_addend` is `u8`, so consumers rely on compact encoded addends for jump-label keys.
