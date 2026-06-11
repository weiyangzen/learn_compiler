# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_igd.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_igd.c`
- Purpose: Intel IGD-specific VFIO extension exposing OpRegion and selected host/LPC config space as extra read-only VFIO regions while virtualizing the OpRegion base config register.
- Important symbols: `vfio_pci_igd_opregion_init()`, `vfio_pci_igd_cfg_init()`, region ops `vfio_pci_igd_regops` and `vfio_pci_igd_cfg_regops`, helper `vfio_pci_is_intel_display()`.
- OpRegion behavior: maps physical OpRegion from config offset `0xfc`, validates signature, optionally maps extended VBT, and rewrites exposed version/RVDA fields in `vfio_pci_igd_rw()` so guest sees a contiguous region even when host VBT is split.
- Config-region behavior: registers read-only host bridge and LPC bridge config regions for Intel platform firmware access, using direct `pci_user_read_config_*()` reads with alignment-aware copying.
- Dependencies/integration: hooks into `vfio_pci_core_register_dev_region()` and marks `vdev->pci_config_map[0xfc..]` as `PCI_CAP_ID_INVALID_VIRT` so generic config access returns the virtualized OpRegion pointer.
- Risks/study notes: code assumes fixed domain/bus/slot topology for host/LPC bridges (`0000:00:00.0`, `0000:00:1f.0`); OpRegion version patching is subtle and specifically compensates for the 2.0 vs 2.1 RVDA semantic mismatch.
