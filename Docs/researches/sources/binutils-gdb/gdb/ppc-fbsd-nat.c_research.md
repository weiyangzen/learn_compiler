# Research: sources/binutils-gdb/gdb/ppc-fbsd-nat.c

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/ppc-fbsd-nat.c`
Purpose: FreeBSD native register access for PowerPC targets, plus kernel-VM PCB recovery support.

Important symbols/configuration:
- `ppc_fbsd_nat_target : fbsd_nat_target` overriding `fetch_registers` and `store_registers`.
- Register transfer helpers:
  - `supply_gregset`, `fill_gregset`
  - `supply_fpregset`, `fill_fpregset`
- `getfpregs_supplies`: identifies whether a requested regno belongs to FP state.
- `ppcfbsd_supply_pcb`: reconstructs register cache state from a FreeBSD `pcb`.
- `INIT_GDB_FILE (ppcfbsd_nat)`: registers native target and BSD KVM support.

Dependencies:
- FreeBSD ptrace API (`PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`), PPC regset helpers from `ppc-fbsd-tdep.*`, `regcache`, `bsd-kvm`.
- PPC target-dependent register numbering from `ppc-tdep.h`.

Integration role:
- Bridges FreeBSD kernel/user register layouts into GDB’s regcache for live native debugging and kernel memory image debugging.

Risks:
- `getfpregs_supplies` asserts presence of an FPU, with comment acknowledging problematic variants like E500.
- PCB reconstruction only supplies a subset of registers and assumes specific saved-register layout (`gp14..gp31` from `pcb_context`).
- ptrace failures are fatal via `perror_with_name`.

Study notes:
- Compare this with `ppc-fbsd-tdep.c` to see how low-level regset descriptions drive supply/collect helpers.
- `ppcfbsd_supply_pcb` is specialized for crash/kernel contexts, not normal ptrace live state.
