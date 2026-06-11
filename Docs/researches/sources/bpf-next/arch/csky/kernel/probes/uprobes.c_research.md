# Research: sources/bpf-next/arch/csky/kernel/probes/uprobes.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/uprobes.c`
Implements C-SKY uprobes and uretprobes. It identifies software breakpoints, analyzes instruction size/simulability, manages XOL single-step state via `thread.trap_no`, optionally simulates instructions instead of stepping, hijacks return addresses through `lr`, and hooks trap notifiers. Integration is generic uprobes plus C-SKY trap handling; risk is correct discrimination between real traps and XOL pseudo-traps.
