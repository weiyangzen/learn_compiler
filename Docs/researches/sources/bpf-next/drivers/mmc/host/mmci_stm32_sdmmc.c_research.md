# Research: sources/bpf-next/drivers/mmc/host/mmci_stm32_sdmmc.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mmci_stm32_sdmmc.c`
- Purpose: STM32 SDMMC-specific MMCI extension adding internal DMA (IDMA), optional linked-list DMA, delay-block based tuning, custom clock/power register programming, busy completion, and signal-voltage switching.
- Important symbols/configuration: `struct sdmmc_idma` manages SG DMA or bounce-buffer fallback; `struct sdmmc_dlyb` plus `sdmmc_tuning_ops` abstract two delay-block families (MP15 vs MP25). `sdmmc_variant_ops` replaces generic DMA/clock/power/busy/voltage-switch behavior.
- DMA path: `sdmmc_idma_validate_data()` decides whether SG elements satisfy STM32 IDMA alignment constraints; otherwise it allocates and uses a coherent bounce buffer. `sdmmc_idma_start()` either programs a single base address or builds an LLI table in coherent memory.
- Clock/power/timing: `mmci_sdmmc_set_clkreg()` uses STM32-specific divider semantics and bus-width bits. `mmci_sdmmc_set_pwrreg()` uses reset plus STM32 power-cycle sequencing rather than generic PL180 semantics. `sdmmc_get_dctrl_cfg()` selects block/SDIO/block-stop modes and, on newer revisions, programs FIFO thresholds.
- Tuning and voltage switch: `sdmmc_execute_tuning()` enables an external/internal delay block only for SDR104/HS200 above 50 MHz, scans phases, and programs the center of the widest passing window. Voltage switching uses `MCI_STM32_VSWITCHEN/VSWITCH` and polls `MCI_STM32_VSWEND`.
- Dependencies: uses MMCI base driver hooks, coherent DMA APIs, `readl_relaxed_poll_timeout()`, reset control, OF second resource mapping for delay block, and MMC tuning helpers (`mmc_send_tuning`, `mmc_get_ext_csd` indirectly through core callbacks).
- Risks: bounce-buffer use silently changes data path; correctness depends on consistent copy-in/copy-out and `host_cookie` ownership. Delay-block support is optional and probe-time failures just skip it, so tuning capability depends on DT/resource wiring. Power-off is implemented through controller reset, not only register writes.
- Study notes: read `sdmmc_variant_init()` first, then follow replaced callbacks from `sdmmc_variant_ops` back into `mmci.c` call sites.
