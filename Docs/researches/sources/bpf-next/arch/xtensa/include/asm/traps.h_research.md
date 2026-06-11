# Research: sources/bpf-next/arch/xtensa/include/asm/traps.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/traps.h`
Purpose: exception/fast-handler declarations and per-CPU exception table definition. Key symbols: `struct exc_table`, `trap_set_handler`, fast handler symbols, `early_trap_init`, `spill_registers`, `struct debug_table`. Integration role: entry code dispatches through this table for early paging, fast exceptions, debug, and IRQ/page-fault routing. Risks/study notes: `EXCSAVE1` points at `exc_table`; handler-slot layout must match assembly offsets.
