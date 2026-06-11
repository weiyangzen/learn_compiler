# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/pcie_bus.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pcie_bus.c`
- PCI transport/probe layer: module params, device detection, BAR mapping, platform-hook setup, DMA-mask negotiation, IRQ bringup, PM notifier registration, and device remove.
- `wil_set_capabilities()` is the key early probe step: it inspects JTAG/chip revision, chooses firmware mappings and names, sets hardware flags like EDMA/reordering/compressed RX status, records assert-code register addresses, and performs parse-only firmware capability extraction.
- Depends on PCI core, runtime/system PM, platform ops, firmware loader, main/reset logic, interface registration, and debugfs.
- Integration role is the top-level driver entry/exit path. It creates `wil6210_priv`, maps CSR space, configures hardware mode, initializes IRQs, performs an initial reset to obtain MAC/capabilities, then registers the wiphy/netdev stack.
- Risks: probe has many rollback stages and side effects; `fw_mapping` is mutated based on hardware revision; MSI fallback behavior depends on platform quirks (`pdev->msi_enabled` used as an “INTx not routed” hint).
- Study notes: Talyn-MB is the branch that forces `use_enhanced_dma_hw`, `use_rx_hw_reordering`, `use_compressed_rx_status`, and `hw_capa_no_flash`.
