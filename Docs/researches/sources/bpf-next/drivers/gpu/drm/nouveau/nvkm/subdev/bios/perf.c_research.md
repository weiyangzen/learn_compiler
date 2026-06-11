# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/perf.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/perf.c`
Purpose: parses BIOS performance-state tables across many historical versions. Important symbols: `nvbios_perf_table/entry/Ep/Se/Sp`, `nvbios_perf_fan_parse`; decodes clocks, voltages, scripts, PCIe speed/width hints, and nested subentries. Dependencies/integration: BIT `'P'`, BMP fallback, PCIe enum constants, and many clock/power tables elsewhere. Risks/study: layout branches are numerous and chipset-specific memory scaling exists (`*1000` vs `*2000`); new versions will silently fail by returning zero.
