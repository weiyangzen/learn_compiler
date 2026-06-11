# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowrom.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowrom.c`
Purpose: PROM shadow backend that reads BIOS from the PROM window after disabling PCI ROM shadowing. Important symbols: `nvbios_prom_init/read/fini`, exported `nvbios_prom`. Dependencies/integration: `nvkm_pci_rom_shadow()` and `shadow.c`. Risks/study: explicitly disabled for some NV40 chipsets; only covers the first 1 MiB.
