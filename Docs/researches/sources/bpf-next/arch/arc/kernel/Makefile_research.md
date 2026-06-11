# Research: sources/bpf-next/arch/arc/kernel/Makefile

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/Makefile`
The kernel Makefile defines the ARC kernel object list and config-gated composition for ISA variants (`entry-compact.o` vs `entry-arcv2.o`, matching interrupt controller objects) plus optional subsystems like SMP, unwind, kprobes, perf, FPU save/restore, and hostlink. `always-$(KBUILD_BUILTIN) := vmlinux.lds` ensures the architecture linker script is always generated for built-in kernels. Integration-wise this is the switchboard that selects the correct low-level runtime per core/feature matrix. Risk: many files are mutually ISA-specific, so config mismatches can silently produce wrong low-level behavior.
