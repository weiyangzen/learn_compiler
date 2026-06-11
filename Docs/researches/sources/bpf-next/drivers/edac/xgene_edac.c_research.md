# Research: sources/bpf-next/drivers/edac/xgene_edac.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/edac/xgene_edac.c`
- Purpose: monolithic EDAC platform driver for APM X-Gene SoCs. It manages four error domains under one parent context: memory controllers (`mcus`), PMD/L1-L2 CPU cache blocks (`pmds`), L3 cache blocks (`l3s`), and SoC/IO bus errors (`socs`).
- Important symbols: `struct xgene_edac` holds shared regmaps, top-level PCP CSR, debugfs root, child lists, and MCU registration masks; `xgene_edac_mc_check()`, `xgene_edac_pmd_check()`, `xgene_edac_l3_check()`, and `xgene_edac_soc_check()` are the core poll/IRQ handlers. Probe walks DT child compatibles like `apm,xgene-edac-mc`, `-pmd[-v2]`, `-l3[-v2]`, `-soc[-v1]`.
- Integration/deps: uses Linux EDAC core (`edac_mc_*`, `edac_device_*`), `syscon` regmaps for CSW/MCB/eFuse/RB, direct MMIO for block CSRs, DT child nodes/resources, optional debugfs injection under `CONFIG_EDAC_DEBUG`, and either polling (`edac_check`) or shared IRQ mode (`xgene_edac_isr`).
- Risks/study notes: MCU IRQ masking is carefully coordinated with `mc_active_mask`/`mc_registered_mask` to avoid uncleared top-level interrupts before all active MCUs register. Child add failures in probe are ignored, so the driver can come up partially without surfacing aggregate failure. `xgene_edac_l3_remove()` and `xgene_edac_soc_remove()` call `edac_device_del_device()` with `l3->edac->dev` / `soc->edac->dev` rather than the per-EDAC device pointer, which is suspicious relative to the add path and worth verifying in-tree against EDAC API expectations.
