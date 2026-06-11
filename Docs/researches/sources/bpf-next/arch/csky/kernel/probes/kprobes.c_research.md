# Research: sources/bpf-next/arch/csky/kernel/probes/kprobes.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/kprobes.c`
Main C-SKY kprobes implementation. It patches text via stop-machine, allocates single-step slots, handles nested/reentered probes, toggles trace-mode single-step bits in `sr`, restores IRQ state, services breakpoint and single-step traps, populates a blacklist, and hijacks return addresses for kretprobes. This is deeply tied to `traps.c`, `entry.S`, and the probe decoder/simulator; risks are text patch atomicity, nested trap recovery, and assumptions about 16/32-bit instruction widths.
