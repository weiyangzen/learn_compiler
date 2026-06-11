# Research: sources/binutils-gdb/gdb/m68k-bsd-nat.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m68k-bsd-nat.c`
- Purpose: native NetBSD/OpenBSD-style m68k register access plus BSD kernel-VM PCB reconstruction.
- Important symbols: `m68k_bsd_nat_target`, `m68kbsd_supply_gregset`, `m68kbsd_supply_fpregset`, `m68kbsd_collect_gregset`, `m68kbsd_collect_fpregset`, `m68kbsd_supply_pcb`.
- Register handling: live inferior access uses `PT_GETREGS`/`SETREGS` and `PT_GETFPREGS`/`SETFPREGS`; FP offsets are delegated to `m68kbsd_fpreg_offset`.
- Kernel-VM support: `m68kbsd_supply_pcb` reconstructs callee-saved register state from `struct pcb`, then reads saved PC from the frame pointer chain.
- Dependencies: BSD ptrace headers, `<machine/reg.h>`, `<machine/pcb.h>`, `netbsd-nat.h`, `bsd-kvm.h`, `m68k-tdep.h`.
- Integration role: registers the native target and adds BSD KVM target support in `INIT_GDB_FILE`.
- Risks: PCB interpretation is explicitly based on a specific NetBSD layout comment; FP/SP PCB indices are conditionally defined for portability, so header mismatches would be dangerous.
- Study notes: this file is a thin native shim; most architecture knowledge stays in `m68k-tdep.c` and `m68k-bsd-tdep.c`.
