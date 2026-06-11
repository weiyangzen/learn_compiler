# Research: sources/bpf-next/arch/openrisc/kernel/Makefile

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/Makefile`
- Purpose: selects built-in OpenRISC kernel objects and feature-gated units.
- Important symbols: core objects (`head.o`, `entry.o`, `time.o`, etc.), optional `jump_label.o`, `smp.o`, `module.o`, `prom.o`, always `patching.o`.
- Dependencies/integration: build graph for arch kernel directory; `vmlinux.lds` is generated via `always-*`.
- Risks/study notes: recent additions like `cacheinfo.o`, `patching.o`, `jump_label.o` indicate newer feature work.
