# Research: sources/binutils-gdb/gdb/ppc-obsd-nat.c

Source group: `group-000337-ad0454975c37`
Grouped report: `Docs/researches/groups/group-000337-ad0454975c37_research.md`

## `sources/binutils-gdb/gdb/ppc-obsd-nat.c`
- Purpose: native ptrace backend for OpenBSD/PowerPC, with conditional support for older systems where FP regs live in `PT_GETREGS`.
- Important symbols/config:
  - `ppc_obsd_nat_target`: live fetch/store implementation.
  - `getfpregs_supplies`: only compiled when `PT_GETFPREGS` exists; same FPU-presence assertion pattern as NetBSD.
  - `fetch_registers`/`store_registers`: always move GPRs through `ppcobsd_gregset`; FP path either piggybacks on `gregset` or uses dedicated `fpregset`.
  - `ppcobsd_supply_pcb`: reconstructs kernel context from OpenBSD `pcb`, `switchframe`, `callframe`.
  - `INIT_GDB_FILE`: populates `ppcobsd_reg_offsets`/`ppcobsd_fpreg_offsets` from native struct `offsetof` values and registers the KVM target.
- Dependencies: OpenBSD machine headers, ptrace, `ppc-obsd-tdep.h`, `obsd-nat.h`, `bsd-kvm`.
- Integration role: runtime/native half of OpenBSD support; it populates offsets directly from host headers instead of fixed constants.
- Risks:
  - Compile-time `#ifdef PT_GETFPREGS` means behavior changes materially across host versions.
  - Mixed old/new FP handling increases supply/collect complexity.
  - PCB unwind assumes specific kernel stack frame organization.
- Study notes: unlike NetBSD/OpenBSD tdep files, this one derives offsets with `offsetof`, which is safer for native builds.
