# Research: sources/bpf-next/drivers/ata/ahci_xgene.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_xgene.c`
- Purpose: AppliedMicro X-Gene AHCI driver with extensive hardware-errata handling: custom hard/soft reset behavior, PMP/FBS workarounds, broken interrupt handling, memory-RAM release, and version-specific ops.
- Important symbols/config: `struct xgene_ahci_context` stores extra CSR windows and per-port `last_cmd` / detected class. `xgene_ahci_qc_issue()` restarts the engine after problematic commands and programs `PORT_FBS.DEV` for PMP. `xgene_ahci_irq_intr()` plus `xgene_ahci_handle_broken_edge_irq()` implement a custom IRQ path for v2.
- Dependencies/integration: uses `ahci_platform_get_resources()`, extra MMIO resources for core/diag/AXI/mux blocks, and version selection from OF/ACPI. Two `ata_port_info` variants define v1/v2 behavioral differences.
- Risks/quirks: this file is errata-dense. Hardreset saves/restores cleared port CSRs; softreset retries to distinguish PMP from non-PMP; custom IRQ handling compensates for a broken edge-trigger latch; memory-RAM init and mux selection are prerequisites before normal AHCI bring-up. State in `last_cmd[]` and `class[]` directly affects later command issue behavior.
- Study notes: this is the most controller-specific implementation in the set. Start with `xgene_ahci_probe()`, then `xgene_ahci_hw_init()`, then the reset/issue/IRQ overrides to understand how much of libahci behavior is being patched around silicon bugs.
