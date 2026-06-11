# Research: sources/bpf-next/drivers/pci/hotplug/s390_pci_hpc.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/s390_pci_hpc.c`
Purpose: very small s390 hotplug backend mapping a `zpci_dev` to a generic `hotplug_slot`, with configure/deconfigure/reset operations backed by SCLP/zPCI helpers. Dependencies/integration: uses `sclp_pci_configure()`, `zpci_scan_configured_device()`, `zpci_deconfigure_device()`, `zpci_hot_reset_device()`, and `pci_hp_register()`; key risks are strict state gating (`STANDBY` vs `CONFIGURED`), refusal to disable SR-IOV PFs with VFs enabled, and intentionally minimal slot status model (`adapter_status` always 1).
