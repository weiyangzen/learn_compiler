# Research: sources/bpf-next/drivers/mmc/host/sdhci.c

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci.c`
- Purpose: core SDHCI host-controller implementation shared by platform drivers. It owns request lifecycle, register programming, DMA/PIO transfer setup, interrupt handling, tuning, power/clock control, suspend/resume, CQE helpers, and host registration.
- Important symbols: `sdhci_host` state is driven through `host->cmd`, `host->data_cmd`, `host->data`, `host->deferred_cmd`, `host->mrqs_done[]`, `host->ier`, `host->flags`, `host->quirks`, `host->quirks2`. Key exported entry points are `sdhci_request()`, `sdhci_set_ios()`, `sdhci_prepare_dma()`, `sdhci_reset()`, `sdhci_execute_tuning()`, `sdhci_add_host()`, `sdhci_remove_host()`, `sdhci_cqe_*()`.
- Configuration and policy: behavior is heavily quirk-gated. Examples include DMA selection/fallback (`SDHCI_USE_SDMA`, `SDHCI_USE_ADMA`, `SDHCI_USE_64_BIT_DMA`), timeout model (`SDHCI_QUIRK_BROKEN_TIMEOUT_VAL`, `SDHCI_QUIRK2_DISABLE_HW_TIMEOUT`), auto-stop selection (`SDHCI_AUTO_CMD12`, `SDHCI_AUTO_CMD23`), and v4 mode / 32-bit block count handling.
- Dependencies: Linux MMC core (`mmc_request`, `mmc_host_ops`, retuning, card-detect, regulators), DMA mapping/engine APIs, PM runtime, LED class, workqueues, timers, waitqueues, and vendor hooks from `struct sdhci_ops`.
- Integration role: generic layer between MMC core and silicon-specific drivers. Platform drivers override selective hooks (`set_clock`, `reset`, `irq`, `set_power`, `platform_execute_tuning`, etc.) while reusing the request engine and host capability setup.
- Risks: many races are state-machine dependent. Watch the split completion path between hard IRQ, threaded IRQ, timers, and `complete_work`; deferred commands after inhibit bits; DMA mapping ownership via `host_cookie`; reset deferral with `pending_reset`; data-finished-before-command (`data_early`); and runtime suspend interactions with `runtime_suspended`, `bus_on`, and SDIO IRQs.
- Study notes: read in phases: host bring-up (`sdhci_setup_host()`/`__sdhci_add_host()`), request send path (`sdhci_request()` -> `sdhci_send_command()`), data path (PIO/SDMA/ADMA helpers), interrupt path (`sdhci_irq()`/`sdhci_thread_irq()`), then tuning/power-management. Exported helpers define the contract platform drivers rely on.
