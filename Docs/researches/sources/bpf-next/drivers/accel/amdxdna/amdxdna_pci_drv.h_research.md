# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.h`
- Purpose: shared driver-private declarations for AMD XDNA PCI devices, client state, logging, device info tables, and device ops vtable.
- Key symbols/config: logging macros, `XDNA_MBZ_DBG`, `amdxdna_dev_ops`, `amdxdna_dev_info`, `amdxdna_dev`, `amdxdna_client`, and helpers `amdxdna_iova_on()/amdxdna_pasid_on()`.
- Dependencies/integration: included by nearly every AMD XDNA source file.
- Risks/study notes: `amdxdna_dev` embeds IOMMU group/domain state globally, so address-mode assumptions are device-wide while PASID validity is per-client.
