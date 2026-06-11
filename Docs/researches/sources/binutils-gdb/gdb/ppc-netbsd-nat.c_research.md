# Research: sources/binutils-gdb/gdb/ppc-netbsd-nat.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-netbsd-nat.c`
- Purpose: native ptrace backend for NetBSD/PowerPC, plus kernel-VM PCB register reconstruction.
- Important symbols/config:
  - `ppc_nbsd_nat_target`: overrides `fetch_registers`/`store_registers`.
  - `getregs_supplies` and `getfpregs_supplies`: decide whether a requested regnum is covered by `PT_GETREGS` or `PT_GETFPREGS`.
  - `fetch_registers`/`store_registers`: call `ptrace`, then bridge through `ppcnbsd_gregset`/`ppcnbsd_fpregset` via generic PPC supply/collect helpers.
  - `ppcnbsd_supply_pcb`: reconstructs a stopped kernel thread from `struct pcb`, `switchframe`, and `callframe`.
- Dependencies: NetBSD machine headers (`reg.h`, `frame.h`, `pcb.h`), generic ptrace infrastructure, `ppc-netbsd-tdep.h` regsets, `bsd-kvm`.
- Integration role: OS-native target implementation for live debugging and kernel crash/KVM inspection on NetBSD/powerpc.
- Risks:
  - Assumes FPU registers exist; it asserts on non-FPU PPC variants.
  - PCB reconstruction is tightly coupled to kernel frame layouts.
  - `ptrace` paths always round-trip through full reg structs even for single-register stores.
- Study notes: pair this with `ppc-netbsd-tdep.c`; this file is runtime transport, while the tdep file defines layouts and ABI behavior.
