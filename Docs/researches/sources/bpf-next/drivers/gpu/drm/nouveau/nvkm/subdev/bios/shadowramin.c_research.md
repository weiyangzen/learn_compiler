# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowramin.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowramin.c`
Purpose: BIOS shadow backend reading the image via PRAMIN VRAM mapping on newer GPUs. Important symbols: `pramin_init/read/fini`, exported `nvbios_ramin`; init validates display state and PRAMIN window placement, then retargets BAR0 PRAMIN to the BIOS region. Dependencies/integration: `shadow.c`, GPU generation-specific MMIO registers, and later cleanup restoring `0x001700`. Risks/study: unsafe on uninitialized hardware, so the guard logic around display-disabled / not-in-VRAM is critical.
