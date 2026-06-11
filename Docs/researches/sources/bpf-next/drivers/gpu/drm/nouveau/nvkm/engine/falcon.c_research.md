# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/falcon.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/falcon.c`
Generic Falcon microcontroller engine framework: enumerates supported classes, allocates context objects, handles Falcon interrupts, loads firmware (self-bootstrapping or split code/data), uploads code/data to Falcon memory or backing VRAM, and starts execution. Important symbols are `nvkm_falcon_oneinit()`, `nvkm_falcon_init()`, firmware naming conventions (`nouveau/nv%02x_fuc%03x*`), and state fields like `version`, `secret`, `code.limit`, `data.limit`, `core`, and `external`. Dependencies span firmware loading, MC/timer/FIFO/channel lookup, GPU memory, and the engine framework. Risks are substantial: firmware selection/upload path differs by Falcon generation, memory limits are hardware-derived, and failures can leave engines unbootable.
