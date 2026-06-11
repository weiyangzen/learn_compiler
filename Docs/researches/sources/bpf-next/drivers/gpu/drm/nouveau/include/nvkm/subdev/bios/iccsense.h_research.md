# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/iccsense.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/iccsense.h`
BIOS parser types for current/power-sense rails. `pwr_rail_t` aggregates mode, extdev id, resistor set, and config; `nvbios_iccsense` owns a dynamic rail array. Integration role is feeding ICCSENSE subdevice setup from board data.
