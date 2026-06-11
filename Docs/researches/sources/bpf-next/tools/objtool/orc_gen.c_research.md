# Research: sources/bpf-next/tools/objtool/orc_gen.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/orc_gen.c`
- Purpose: generates deduplicated ORC unwind sections from analyzed instruction CFI.
- Important symbols: `struct orc_list_entry`, `orc_list_add()`, `alt_group_len()`, `orc_create()`.
- Dependencies: objtool check/ORC/warn APIs, kernel list helpers.
- Integration role: walks text sections/instructions, emits one ORC state per change plus section terminators, then creates `.orc_unwind` and paired IP/reloc sections.
- Risks/study notes: alternative groups are flattened byte-by-byte via `alt_group->cfi`; deduplication is purely `memcmp` on `struct orc_entry`, so padding/layout stability matters.
