# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pcir.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pcir.c`
Purpose: parser for the standard PCIR/RGIS/NPDS ROM header. Important symbols: `nvbios_pcirTe()` locates the PCIR block from ROM offset `0x18`, and `nvbios_pcirTp()` extracts vendor/device/class/image metadata. Dependencies/integration: base dependency for image walking and ROM validation. Risks/study: supports three signatures, not just `PCIR`; callers rely on `image_size * 512`.
