# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.c`
- Purpose: top-level PCI driver: probe/remove, BAR mapping, IRQ setup, DMA capability enablement, PM hooks, skb DMA helpers, and hibernation notifier handling.
- Important symbols: `ipc_pcie_probe`, `ipc_pcie_remove`, `ipc_pcie_resources_request`, `ipc_pcie_config_init`, `ipc_pcie_suspend/resume`, `ipc_pcie_addr_map/unmap`, `ipc_pcie_alloc_skb`, module init/exit.
- Dependencies/integration: creates the root `iosm_pcie` object, then initializes IMEM; owns PCI BAR numbers, MSI vector count, BIOS ACPI sleep-policy readout, and all DMA mapping for skb transport.
- Risks: probe failure unwinding crosses PCI, MMIO, IRQ, and IMEM layers; PM behavior differs by BIOS-selected `D0L12` vs `D3L2`; unregister/re-register on hibernation is unusual and worth checking for races with existing users.
- Study notes: this is the outermost lifecycle file; when tracking a device bring-up bug, follow `probe -> resources_request -> ipc_imem_init`.
