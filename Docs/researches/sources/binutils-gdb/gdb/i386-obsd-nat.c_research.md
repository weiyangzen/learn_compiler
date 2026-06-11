# Research: sources/binutils-gdb/gdb/i386-obsd-nat.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-obsd-nat.c`
- Purpose: native OpenBSD/i386 support for PCB-based kernel debugging and sigtramp-location bootstrap.
- Important symbols: `i386obsd_supply_pcb`; `the_i386_obsd_nat_target`; init-time sysctl logic that sets `i386obsd_sigtramp_start_addr`/`end_addr`.
- Dependencies: BSD nat templates, OpenBSD `pcb`/`switchframe`, `sysctl` `VM_PSSTRINGS`, `bsd-kvm`, globals declared in `i386-obsd-tdep.c`.
- Integration role: adds the native inferior target, kernel-VM support, and optionally updates sigtramp address bounds from the running system.
- Risks: PCB decoding branches on `PCB_SAVECTX`; the sigtramp-address heuristic depends on `vm.psstrings` layout and assumes the trampoline sits directly below argv/env storage.
- Study notes: the native file and tdep file communicate through mutable global sigtramp bounds, which is a notable cross-file coupling.
