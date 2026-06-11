# Research: sources/binutils-gdb/gdb/i386-fbsd-nat.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-fbsd-nat.c`
- Purpose: native FreeBSD/i386 target implementation for live inferior register access, resume behavior, and kernel-VM PCB reconstruction.
- Important symbols: `i386_fbsd_nat_target` overrides `fetch_registers`, `store_registers`, `read_description`, `resume`; `have_ptrace_xmmregs` caches SSE capability; `i386fbsd_supply_pcb` reconstructs callee-saved state from `struct pcb`.
- Dependencies: FreeBSD `ptrace` requests (`PT_GETREGS`, `PT_GETFPREGS`, `PT_GETXMMREGS`, `PT_GETXSTATE`, `PT_GETFSBASE`, `PT_GETGSBASE`), regset helpers from `i386-fbsd-tdep.h`, XSAVE/FXSAVE/FSAVE helpers from `i387-tdep.h`, x86 FreeBSD nat base classes.
- Integration role: registered via `add_inf_child_target`; also hooks `bsd_kvm_add_target` for kernel virtual memory images. `read_description` selects the target description dynamically from XSAVE/XMM availability.
- Risks: capability probing is runtime and OS-version-sensitive; fetch/store paths rely on early returns to avoid expensive FP/XSAVE reads; `resume` contains a FreeBSD-specific EFLAGS trace-flag workaround that is subtle and easy to regress.
- Study notes: this file is the live-native counterpart to `i386-fbsd-tdep.c`; pay attention to the fallback order `XSAVE -> XMM -> FPREGS` and the fact that fs/gs base handling is conditional on kernel support macros.
