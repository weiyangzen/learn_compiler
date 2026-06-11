# Research: sources/bpf-next/drivers/pci/hotplug/pnv_php.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pnv_php.c`
Purpose: PowerNV platform hotplug driver managing firmware-powered slot activation, dynamic device-tree attach/detach, hierarchical slot registration, surprise hotplug IRQs, and PowerNV-specific recovery paths. Dependencies/integration: uses OPAL/PNV hooks (`pnv_pci_*`, `opal_msg`), OF changesets/FDT unflattening, EEH freeze/thaw, and generic `pci_hp_*` APIs; highest-risk areas are device-tree lifetime management (`fdt`, `dt`, changeset ordering), recursive slot tree ownership via `kref`, IRQ/MSI(X) enable/disable sequencing, and retry-heavy firmware/reset paths in `pnv_php_activate_slot()`.
