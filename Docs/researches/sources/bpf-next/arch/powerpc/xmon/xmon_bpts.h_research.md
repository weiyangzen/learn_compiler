# Research: sources/bpf-next/arch/powerpc/xmon/xmon_bpts.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/powerpc/xmon/xmon_bpts.h`
Purpose: shared breakpoint-table constants between C and assembly.

Important symbols/configuration: `NBPTS` = 256; `BPT_SIZE = sizeof(ppc_inst_t) * 2`; `BPT_WORDS`; external `bpt_table[]`.

Dependencies/integration: used by `xmon_bpts.S` for storage size and by `xmon.c` for table indexing, offset math, and breakpoint trampolines.

Risks: assumes two instruction slots per breakpoint trampoline; that assumption is baked into address calculations and offset handling.

Study notes: `BPT_SIZE` drives `in_breakpoint_table()` math in `xmon.c`.
