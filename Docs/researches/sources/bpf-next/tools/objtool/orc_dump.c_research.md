# Research: sources/bpf-next/tools/objtool/orc_dump.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/orc_dump.c`
- Purpose: standalone dumper for existing `.orc_unwind` metadata.
- Important symbols: `orc_dump()`.
- Dependencies: raw libelf/GElf APIs, asm ORC types, objtool ORC printer.
- Integration role: reads `.orc_unwind`, `.orc_unwind_ip`, optional `.rela.orc_unwind_ip`, and prints each ORC entry with either symbol+addend or direct IP.
- Risks/study notes: tolerant of missing ORC sections by returning 0; mixes raw libelf traversal with a dummy `struct elf` only for endianness/printing context.
