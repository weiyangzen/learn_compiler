# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pci.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pci.h`
PCI subdevice definition. `struct nvkm_pci` carries AGP details, negotiated PCIe speed/width, and MSI state; helpers read/write config space, manage ROM shadowing, and set PCIe link parameters. Integration role is bus-level configuration and speed control. Risk is direct config-space manipulation and AGP/PCIe mode handling.
