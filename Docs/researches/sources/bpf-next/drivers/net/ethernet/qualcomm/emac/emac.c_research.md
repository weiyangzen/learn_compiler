# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac.c`
Purpose: main Qualcomm EMAC network driver: probe/remove, clocks, IRQ/NAPI, netdev ops, reset/reinit, stats, and SGMII/PHY integration. Important symbols include `emac_reinit_locked()`, ISR/NAPI paths, `emac_open()/emac_close()`, clock phase init helpers, `emac_probe()`, and the workqueue-based recovery path. Dependencies are broad: EMAC MAC/PHY/SGMII submodules, platform resources, clocks, DMA mask setup, and Linux netdev registration. Risks/study notes: error unwinding is manual and assumes external PHY/SGMII setup order; `emac_remove()` frees the core IRQ even though open/close also request/free it, so lifetime analysis around unregister/remove is worth checking.
