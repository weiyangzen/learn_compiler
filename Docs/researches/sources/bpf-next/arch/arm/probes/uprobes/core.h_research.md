# Research: sources/bpf-next/arch/arm/probes/uprobes/core.h

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/probes/uprobes/core.h`
- Small interface header exporting the ARM uprobes decoder entry points and `uprobes_probes_actions[]`.
- Its role is purely glue between `core.c`, `actions-arm.c`, and the shared ARM probe decoder; notable study point is that decode helpers are split by operand class (`decode_pc_ro`, `decode_wb_pc`, `decode_ldr`, etc.), mirroring decoder table entries.
