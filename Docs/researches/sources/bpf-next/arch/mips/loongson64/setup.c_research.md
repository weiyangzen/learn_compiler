# Research: sources/bpf-next/arch/mips/loongson64/setup.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/setup.c`
Purpose: final DT handoff into generic architecture setup. It stores `loongson_fdt_blob` globally and calls `__dt_setup_arch()` from `plat_mem_setup()` when a blob is present. Integration role is thin but critical for DT-booted systems.
