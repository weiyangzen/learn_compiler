# Research: sources/elfutils/libelf/elf32_offscn.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_offscn.c`
Purpose: finds a section by exact file offset.

Important symbols/configuration:
- `elfw2(...,offscn)(Elf *elf, ElfW2(...,Off) offset)`.
- Ensures section headers are loaded first if section nodes exist but header pointers are still null.
- Iterates linked `Elf_ScnList` blocks and scans `runp->data[i].shdr->sh_offset`.
- If multiple sections share an offset, it prefers a nonempty, non-`SHT_NOBITS` section.

Dependencies:
- `libelfP.h`, libc assert/stddef/stdlib.
- Uses `getshdr`, lock helpers, and `SHT_NOBITS`.

Integration role:
- Utility lookup for consumers mapping raw file offsets back to sections.
- Works over libelf’s internal chunked section-list representation rather than the raw header table alone.

Risks:
- Exact-offset match only; does not locate sections containing an offset range.
- Empty sections sharing an offset are intentionally skipped, which is convenient for many callers but may hide the exact zero-sized section a caller expected.
- Depends on section-list completeness across `runp->next` chains.

Study notes:
- The “prefer nonempty section” heuristic is the main semantic detail here.
- Failure is reported as `ELF_E_INVALID_OFFSET`, not “not found” via a distinct sentinel beyond `NULL`.
