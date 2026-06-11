# Research: sources/bpf-next/fs/proc/Makefile

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/Makefile`
- Purpose: build manifest for procfs object composition.
- Important symbols: top-level `obj-y += proc.o`, composite `proc-y`, and conditional inclusions like `proc-$(CONFIG_PROC_SYSCTL) += proc_sysctl.o`, `proc-$(CONFIG_PROC_VMCORE) += vmcore.o`.
- Dependencies: reflects Kconfig-controlled compilation and the MMU split between `task_nommu.o` and `task_mmu.o`; also sets a per-file warning suppression for `task_mmu.o`.
- Integration role: defines the concrete procfs object graph the kernel links, so it is the quickest map from feature toggles to implementation files.
- Risks: build-time only, but missing/incorrect object wiring would silently drop proc entries or feature support.
- Study notes: use this file as the index for procfs subsystem boundaries; `base.o`, `generic.o`, `array.o`, and `fd.o` are the main per-task/proc tree core in this subset.
