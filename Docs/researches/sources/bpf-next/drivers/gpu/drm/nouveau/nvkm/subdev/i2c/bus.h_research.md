# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.h`
- Purpose: bus framework interface and logging macros.
- Important symbols/config: `nvkm_i2c_bus_func`, ctor/new/del/init/fini/probe prototypes, generation-specific bus factory declarations, and `BUS_*` macros.
- Dependencies: `pad.h`.
- Integration role: shared contract between generic bus core and per-generation hardware bus implementations.
- Risks: backends can choose either line-level control or direct `.xfer`; generic code must tolerate both styles.
- Study notes: the header shows which generation-specific bus constructors exist and how little surface area they need to implement.
