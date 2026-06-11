# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7d.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clca7d.h`
Large Blackwell-era display core class header for `NVCA7D`, extending earlier display control with update/notifier/interlock routing, SOR control, window ownership/physical mapping, richer head control, cursor/CRC/OLUT/tile programming. It depends on the same DRF-style packing model as other class headers, appears to supersede/extend `NVC57D`, and risks include duplicated-looking enums across generations, many indexed register families, and semantic traps around lock pins, physical windows, overfetch, and address-target encodings.
