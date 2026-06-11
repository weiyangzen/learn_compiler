# Research: sources/bpf-next/arch/arm/kernel/Makefile

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/Makefile`
Purpose: build graph for `arch/arm/kernel`. Important symbols/config: object lists gated by many `CONFIG_*` options, tracing-related `CFLAGS_REMOVE_*`, `always-$(KBUILD_BUILTIN) := vmlinux.lds`, and special `head-inflate-data.o` frame-size relaxation. Dependencies/integration: drives which core arch objects participate in the ARM kernel build. Risks/study: config gating here explains why many source files are optional or mutually exclusive.
