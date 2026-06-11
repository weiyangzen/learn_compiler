# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/drv.c

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/drv.c`

- Purpose: PCI driver front door for iwlwifi PCIe devices. It declares the PCI ID tables, refines device naming/config selection, probes/removes the transport, handles suspend/resume glue, and registers the PCI driver.
- Important symbols: `iwl_hw_card_ids[]` is the coarse PCI match table mapping IDs to `iwl_mac_cfg`; `iwl_dev_info_table[]` is a richer reverse-scanned refinement table using subdevice/RF/CDB/BW/discrete matching; `iwl_pci_find_dev_info()` implements that selection logic; `iwl_pci_probe()` performs BAR validation, enablement, mapping, HW revision sanity check, and hands off to `iwl_pci_gen1_2_probe()`; `_iwl_pci_resume()` contains the resume/power-loss detection path.
- Configuration and dependencies: depends on PCI core APIs, ACPI headers, transport probe/remove/resume helpers from `gen1_2`, and a large set of hardware config objects supplied elsewhere. Power-management behavior is conditional on `CONFIG_PM_SLEEP`.
- Integration role: this file binds Linux PCI enumeration to the Intel wireless transport stack. The ID tables are effectively part of the driver’s hardware support ABI.
- Risks: `iwl_pci_find_dev_info()` scans the refinement table from the end, so later entries intentionally override earlier generic ones; table order is semantically important. Resume logic uses scratch-register heuristics that differ by device family and decides whether to fully reinitialize the NIC. The probe path only does minimal hardware liveness validation before delegating deeper setup.
- Study notes: read the macros first (`IWL_PCI_DEVICE`, `IWL_DEV_INFO`, `SUBDEV_MASKED`, `RF_TYPE`, etc.); they encode most of the table semantics. The coarse PCI ID table answers “supported at all,” while `iwl_dev_info_table` answers “which exact product/config name.”
