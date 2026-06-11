# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fb.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fb.h`
Framebuffer/memory-controller subdevice and RAM description. `struct nvkm_fb` tracks VPR scrubber firmware, sysmem flush page, RAM object, compression-tag allocator, tile regions, page size, and MMU helper memories; `struct nvkm_ram` describes VRAM heaps, ranks/parts, mode registers, and target/former transition states, with many constructor declarations. Integration role is physical memory management and tiling/compression coordination. Risks include tag allocation synchronization, memory-type semantics, and generation-specific RAM programming.
