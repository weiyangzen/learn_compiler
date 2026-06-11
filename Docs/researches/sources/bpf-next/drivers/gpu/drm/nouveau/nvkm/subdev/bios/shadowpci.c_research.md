# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowpci.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowpci.c`
Purpose: BIOS shadow backends that map the PCI ROM either through standard PCI ROM enable/map APIs or platform ROM addresses. Important symbols: `pcirom_init/read/fini`, `platform_init/fini`, exported `nvbios_pcirom` and `nvbios_platform`. Dependencies/integration: used by `shadow.c` as writable ROM-backed sources. Risks/study: careful cleanup/disable ordering matters; the style `if (ret = ...)` is intentional but review-hostile.
