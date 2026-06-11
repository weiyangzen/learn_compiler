# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie.c`
This is the bus-generic PCIe frontend: it probes the PCI device, maps BARs, chooses a chip-specific backend (`pearl` or `topaz`), configures DMA/interrupt mode, starts asynchronous firmware bring-up, and on success calls `qtnf_core_attach()` plus debugfs registration. Important symbols are the module params (`use_msi`, `tx_bd_size_param`, `rx_bd_size_param`, `flashboot`, `fw_blksize_param`), `qtnf_pcie_control_tx()`, `qtnf_pcie_fw_boot_done()`, `qtnf_pcie_probe()`, and `qtnf_pcie_remove()`. Dependencies are the PCI core, shared-memory IPC, core attach/detach, and chip-specific allocators; main risks are error-path cleanup, async `fw_work` lifetime, MSI fallback behavior, and declaring firmware dead on SHM timeout.
