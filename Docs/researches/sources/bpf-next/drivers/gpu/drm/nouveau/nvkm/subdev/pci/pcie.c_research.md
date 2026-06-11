# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/pcie.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/pcie.c`
- Purpose: generic PCIe management layer handling version upgrade, max/current speed reporting, and runtime link-speed requests.
- Important symbols: `nvkm_pcie_speed()` maps kernel bus enums to driver enums; `nvkm_pcie_oneinit()/init()/set_link()` coordinate backend hooks and cache requested `pci->pcie.speed/width`.
- Dependencies: per-backend `nvkm_pci_func.pcie` callbacks, kernel PCI bus speed values.
- Integration role: central orchestration layer used from PCI subdevice lifecycle in `base.c`.
- Risks: width is stored but backend APIs often ignore it; unknown bus speeds are clamped awkwardly (`0x17` treated as 8.0GT/s); version checks hard-fail link changes on pre-v2 PCIe.
