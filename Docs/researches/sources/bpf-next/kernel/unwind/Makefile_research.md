# Research: sources/bpf-next/kernel/unwind/Makefile

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/unwind/Makefile`
- Purpose: build rule for user-unwind support objects.
- Important symbols/config: `obj-$(CONFIG_UNWIND_USER) += user.o deferred.o`.
- Dependencies/config: both runtime files are compiled only when `CONFIG_UNWIND_USER` is enabled.
- Integration role: couples generic user unwinding and deferred-unwind infrastructure into the kernel build.
- Risks: none beyond config gating.
- Study notes: useful anchor for understanding that `deferred.c` depends on `user.c`.
