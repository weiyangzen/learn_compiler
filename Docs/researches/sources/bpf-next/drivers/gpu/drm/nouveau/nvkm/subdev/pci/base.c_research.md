# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/base.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/base.c`
- Purpose: common PCI subdevice lifecycle, config-space access helpers, MSI enablement, AGP/PCIe initialization, and ROM shadow toggle.
- Important symbols: `nvkm_pci_rd32/wr08/wr32/mask`, `nvkm_pci_rom_shadow()`, `nvkm_pci_new_()` constructor, subdev hooks `oneinit/preinit/init/fini/dtor`.
- Dependencies: AGP hooks, PCIe helpers, core device/pci abstractions, MSI kernel APIs.
- Integration role: all per-generation PCI backends instantiate through `nvkm_pci_new_()` and provide only `struct nvkm_pci_func`.
- Risks: MSI enable defaults are chipset- and endian-dependent; constructor silently disables MSI if backend lacks `msi_rearm`; lifecycle order matters because AGP and PCIe paths are mutually exclusive.
