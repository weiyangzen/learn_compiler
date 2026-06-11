# Research: sources/bpf-next/arch/loongarch/include/asm/kgdb.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kgdb.h`
KGDB register layout and breakpoint ABI. It defines GDB-visible register numbering/counts, buffer sizing, instruction size, key register indices, and declares `kgdb_breakinst()`, `arch_kgdb_breakpoint()`, and optional breakpoint handler support. Integration is the remote-debugging stub; study the exact register packet layout because GDB compatibility depends on it.
