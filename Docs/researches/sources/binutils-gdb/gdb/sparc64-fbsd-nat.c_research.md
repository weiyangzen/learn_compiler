# Research: sources/binutils-gdb/gdb/sparc64-fbsd-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-fbsd-nat.c`
FreeBSD/sparc64 native target glue plus kernel-VM PCB reconstruction. It instantiates `sparc_target<fbsd_nat_target>`, sets `sparc_gregmap = &sparc64fbsd_gregmap`, and exposes `sparc64fbsd_kvm_supply_pcb` which synthesizes `%npc` and loads register windows from the stack. Risk/study note: PCB-based recovery assumes windows were flushed and only seeds a minimal architectural state before `sparc_supply_rwindow` fills the rest.
