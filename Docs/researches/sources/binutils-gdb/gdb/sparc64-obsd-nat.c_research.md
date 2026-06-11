# Research: sources/binutils-gdb/gdb/sparc64-obsd-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-obsd-nat.c`
OpenBSD/sparc64 native target glue and kernel-VM PCB support. It installs SPARC64 supply/collect hooks and OpenBSD-specific membership predicates, sets greg/fpreg maps, registers `sparc_target<obsd_nat_target>`, and exposes `sparc64obsd_supply_pcb` for `bsd-kvm`. Integration role is the OpenBSD-native counterpart to the generic SPARC64 backend; study note: unlike NetBSD’s mixed-bitness nat file, this one is straight 64-bit.
