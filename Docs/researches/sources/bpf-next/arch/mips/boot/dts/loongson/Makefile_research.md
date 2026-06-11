# Research: sources/bpf-next/arch/mips/boot/dts/loongson/Makefile

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/dts/loongson/Makefile`
Purpose: build Loongson DTBs, with override support via `CONFIG_BUILTIN_DTB_NAME`. Important configuration: if a builtin DTB name is set, only that DTB is built; otherwise default families are emitted. Integration: supports both generic multi-DTB and single-builtin workflows. Risks/study notes: `CONFIG_BUILTIN_DTB_NAME` bypasses the normal per-machine lists.
