# Research: sources/bpf-next/drivers/mmc/host/sunxi-mmc.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/sunxi-mmc.c`
- Purpose: Allwinner `sunxi` SD/MMC host controller driver supporting multiple SoC variants via per-compatible `sunxi_mmc_cfg` tables, DMA descriptors, clock/timing modes, voltage switching, and runtime PM.
- Important symbols/config: `struct sunxi_mmc_host`, `struct sunxi_mmc_cfg`, `struct sunxi_idma_des`; request flow is `sunxi_mmc_request()` -> DMA setup/start -> IRQ accumulation -> `sunxi_mmc_finalize_request()`; timing/clock policy lives in `sunxi_mmc_clk_set_rate()`/`sunxi_mmc_clk_set_phase()`.
- Dependencies/integration: depends on `sunxi-ng` clock helpers (`sunxi_ccu_set/get_mmc_timing_mode`), regulators, reset controller, DT match data, MMC core voltage-switch and SDIO-IRQ callbacks; coherent descriptor memory is allocated in probe.
- Risks/study notes: `sunxi_mmc_map_dma()` calls `dma_map_sg()` before validating SG alignment and returns `-EINVAL` without unmapping on alignment failure; all interrupt error cases collapse mostly to `-ETIMEDOUT` in finalize, so software-visible error fidelity is coarse; new/old timing mode handling is highly SoC-specific and gates higher-speed capabilities.
