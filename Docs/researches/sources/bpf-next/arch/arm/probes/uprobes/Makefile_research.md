# Research: sources/bpf-next/arch/arm/probes/uprobes/Makefile

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/probes/uprobes/Makefile`
- Builds ARM uprobes support only when `CONFIG_UPROBES=y`, linking `core.o` and `actions-arm.o`.
- Integration is minimal but important: this is the architecture-specific hook point that plugs ARM decode/single-step logic into generic uprobes.
