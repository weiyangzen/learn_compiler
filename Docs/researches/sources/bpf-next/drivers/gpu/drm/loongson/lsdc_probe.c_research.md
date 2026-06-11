# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_probe.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_probe.c`
Purpose: CPU/platform identification helper for Loongson systems. The main symbol is `loongson_cpu_get_prid()`, which reads PRID differently on LoongArch vs MIPS and splits implementation/revision fields for higher-level policy/debug use. Integration role: this is auxiliary platform introspection, currently used by debugfs reporting.
