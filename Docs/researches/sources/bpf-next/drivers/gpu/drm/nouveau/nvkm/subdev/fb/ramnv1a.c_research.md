# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv1a.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv1a.c`
**Purpose:** NV1A integrated/stolen-memory RAM sizing. **Key symbols/config:** Locates the host bridge on bus 0, device 0:1, then reads chipset-specific PCI config words (`0x7c` or `0x84`) to derive stolen memory in MiB. **Dependencies/integration:** Returns `NVKM_RAM_TYPE_STOLEN` using `nv04_ram_func`. **Risks/study notes:** Probe depends on PCI topology being accessible exactly as expected.
