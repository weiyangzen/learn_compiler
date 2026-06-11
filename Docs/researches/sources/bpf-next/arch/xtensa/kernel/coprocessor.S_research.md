# Research: sources/bpf-next/arch/xtensa/kernel/coprocessor.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/coprocessor.S`
Purpose: lazy coprocessor save/load and exception handling. Key symbols: per-CP save/load stubs, jump table, `fast_coprocessor`, `coprocessor_flush`. Dependencies: `thread_info` ownership fields, `exc_table` owner slots, SMP memory-ordering comments. Integration role: enables lazy coprocessor context switching and exception-driven ownership transfer. Risks/study notes: SMP ownership protocol is subtle; barriers pair with C code and must remain consistent.
