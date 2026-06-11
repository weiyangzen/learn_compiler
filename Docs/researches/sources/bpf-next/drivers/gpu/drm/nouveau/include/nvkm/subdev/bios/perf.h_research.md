# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/perf.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/perf.h`
Performance table parser. `nvbios_perfE` carries pstate, fan/voltage, multiple domain clocks, script id, and PCIe speed/width; subentries and a small `perf_fan` helper are also defined. Integration role is core VBIOS performance-state extraction. Risk is high because many thermal/clock decisions likely consume this directly.
