# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii.c`
Purpose: common SGMII orchestration layer for Qualcomm EMAC, including ops dispatch, link autoneg setup, interrupt handling, reset flow, and ACPI/DT matching. Important symbols are the thin wrappers (`emac_sgmii_init/open/close/link_change/reset`), `emac_sgmii_irq_clear()`, `emac_sgmii_interrupt()`, common open/close/link-change/reset helpers, `sgmii_ops` instances, and `emac_sgmii_config()`. Dependencies span Linux IRQ/ACPI/OF APIs plus shared register macros from `emac.h`; integration role is bridging platform discovery to SoC-specific init implementations and tying SGMII fault recovery into `adpt->work_thread`. Risks/study notes: interrupt status is read into `u8` even though `readl()` returns 32 bits; resource mapping uses raw `ioremap`/`iounmap` rather than devm, and common close always calls `free_irq()` even when `irq == 0`.
