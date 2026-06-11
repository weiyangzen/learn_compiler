# Research: sources/bpf-next/drivers/bcma/host_pci.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/host_pci.c`
Purpose: BCMA bus host adapter for a BCMA device exposed over conventional PCIe.

Important symbols/configuration: window switching is handled by `bcma_host_pci_switch_core` and `bcma_host_pci_provide_access_to_core`; `bcma_host_pci_ops` supplies per-core read/write/block/wrapper accessors; probe/remove are `bcma_host_pci_probe`/`bcma_host_pci_remove`; exported runtime hooks are `bcma_host_pci_{up,down,irq_ctl}`. Device IDs are enumerated in `bcma_pci_bridge_tbl`.

Dependencies/integration: uses PCI enable/request/iomap APIs, `bcma_init_bus`, `bcma_bus_scan`, `bcma_bus_register`, and the PCIe-vs-PCIe2 decision from scan results. `main.c` registers this driver when `CONFIG_BCMA_HOST_PCI` is enabled.

Risks: BAR window switching means register access correctness depends on `mapped_core` discipline; scan-before-register ordering matters because `host_is_pcie2` is inferred from discovered cores; probe has multiple cleanup paths and assumes PCIe only.

Study notes: special fixed windows are used for chipcommon/PCIe cores to avoid unnecessary BAR retargeting; suspend clears `mapped_core` to force a safe remap on resume.
