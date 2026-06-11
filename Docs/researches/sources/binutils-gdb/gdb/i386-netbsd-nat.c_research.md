# Research: sources/binutils-gdb/gdb/i386-netbsd-nat.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-netbsd-nat.c`
- Purpose: native NetBSD/i386 support for kernel virtual memory debugging plus generic BSD native inferior hookup.
- Important symbols: `i386nbsd_supply_pcb`; `the_i386_nbsd_nat_target` as `i386_bsd_nat_target<nbsd_nat_target>`.
- Dependencies: BSD nat templates, NetBSD `struct pcb` and `struct switchframe`, `bsd-kvm`.
- Integration role: registers the native child target and supplies a PCB decoder for `bsd_kvm_add_target`.
- Risks: PCB reconstruction assumes a specific `cpu_switch()`/`switchframe` layout and reads raw kernel memory at saved `%esp`; wrong kernel ABI would yield bogus unwind state.
- Study notes: compared with FreeBSD/OpenBSD nat files, this one is very small because most live-native behavior is inherited from the generic BSD nat template.
