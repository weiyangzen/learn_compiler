# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_core.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_core.c`
- Main PCI probe/remove/shutdown flow for BNGE: enables PCI, maps BARs, initializes HWRM resources, registers with firmware, registers devlink, sets default network config, sets up auxiliary RDMA device support, allocates IRQs/netdev, and tears everything down in reverse order.
- Important symbols are `bnge_probe_one`, `bnge_remove_one`, `bnge_fw_register_dev`, `bnge_fw_unregister_dev`, `bnge_func_qcaps`, `bnge_func_qrcaps_qcfg`, and the PCI ID table currently containing only Broadcom `0x1780` (`BCM57708`). `bnge_aux_registered()` is a small state query exported within the driver.
- Depends on devlink, HWRM/HWRM-lib, link config, resource allocators, IRQ/netdev helpers, and the auxiliary layer. Integration role is module entrypoint and overall orchestrator for the new ThorUltra NIC stack.
- Risks/study notes: probe sequencing is strict and failure unwinding is extensive; `dma_set_mask_and_coherent()` return value is ignored; much behavior depends on unseen helpers, so studying real device bring-up requires following HWRM/resource/netdev modules next.
