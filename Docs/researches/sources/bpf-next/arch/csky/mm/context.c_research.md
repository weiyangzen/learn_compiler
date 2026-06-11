# Research: sources/bpf-next/arch/csky/mm/context.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/context.c`
Binds the generic ASID allocator to C-SKY MM contexts. It defines per-CPU `active_asids`/`reserved_asids`, exposes `check_and_switch_context`, flushes local TLB on pending context rollover, and initializes allocator state at early boot. Integration is context-switch/MMU code; study note is that `CONFIG_CPU_ASID_BITS` must exceed CPU count.
