# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/npde.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/npde.c`
Purpose: parses the NPDE extension after PCIR in ROM images. Important symbols: `nvbios_npdeTe()` aligns to a 16-byte boundary after PCIR and validates `"NPDE"`, `nvbios_npdeTp()` extracts image size and last-image flag. Dependencies/integration: used by `image.c` for non-`0x70` image sizing. Risks/study: the assignment inside `if (data = ...)` is intentional but easy to misread during review.
