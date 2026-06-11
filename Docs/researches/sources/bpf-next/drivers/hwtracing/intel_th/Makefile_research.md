# Research: sources/bpf-next/drivers/hwtracing/intel_th/Makefile

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/Makefile`
- Purpose: build composition for Intel Trace Hub modules.
- Important symbols/configuration: `intel_th.o` from `core.o` plus optional `debug.o`; separate objects for PCI, ACPI, GTH, STH, MSU, PTI; extra `intel_th_msu_sink.o` also tied to `CONFIG_INTEL_TH_MSU`.
- Dependencies/integration: maps the Kconfig symbols to concrete module/object names and shows that MSU support is split into two loadable pieces.
- Risks/study notes: this file is useful for quickly identifying source boundaries and optional debug code, but it encodes no runtime behavior itself.
