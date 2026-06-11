# Research: sources/binutils-gdb/gdb/sparc64-linux-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-linux-nat.c`
Linux/UltraSPARC native target glue. It subclasses `linux_nat_target`, adds an ADI-specific `low_forget_process` hook, defines a Linux ptrace gregset map, exports `supply_*`/`fill_*` helpers for procfs/core interaction, and initializes global SPARC maps plus the Linux inferior target. Integration role is OS binding around generic SPARC64 nat and tdep logic; study note: FP mapping intentionally reuses `sparc64_bsd_fpregmap`.
