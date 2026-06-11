# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/Kbuild

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/Kbuild`
- Purpose: build manifest for the NVKM I2C subdevice and its per-generation pads/buses/AUX implementations.
- Important symbols/config: adds `base`, generation-specific device frontends, pad/bus/aux backends, and external encoder driver `anx9805.o` to `nvkm-y`.
- Dependencies: Linux kbuild.
- Integration role: determines which implementations are linked into Nouveau; notably includes both hardware-AUX and software bit-banged bus support.
- Risks: omission here would silently remove runtime support even if source exists.
- Study notes: the file reveals the layering: core + pad + bus + aux + external bridge drivers.
