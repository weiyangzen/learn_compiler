# Research: sources/bpf-next/drivers/mmc/host/mmci.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mmci.c`
- Purpose: main ARM PrimeCell PL180/PL181 MMCI host driver, plus ST/STM32/Qualcomm/Ux500 variant handling. It owns request sequencing, command/data state machines, DMA-vs-PIO selection, IRQ handling, runtime PM, probe/remove, and capability registration with the MMC core.
- Important symbols/configuration: many `static struct variant_data` instances encode per-SoC register semantics and quirks (`fifosize`, `clkreg_*`, `busy_detect*`, `datactrl_*`, `mmcimask1`, `opendrain`, `init`). The AMBA ID table binds hardware IDs to these variant descriptors. Module param `fmax` provides default max frequency fallback.
- Core flow: `mmci_request()` validates data, preloads next DMA job if present, optionally starts data first (`datactrl_first` or reads), then starts SBC/CMD. Completion is split across `mmci_cmd_irq()` and `mmci_data_irq()`, with `mmci_request_end()` finalizing via `mmc_request_done()`.
- DMA/PIO split: generic DMA-engine glue is compiled under `CONFIG_DMA_ENGINE`; `mmci_dmae_*` handles channel setup, SG mapping, prep/start/finalize/error, and can fall back permanently to PIO on buggy DMA detection. PIO uses `sg_mapping_iter` and FIFO threshold interrupts via `mmci_pio_irq()`.
- Variant-specific integration: `variant->init` installs host ops; Ux500 variants add DAT0 busy state-machine handling; STM32/Qualcomm variants delegate to external files through `sdmmc_variant_init()` / `qcom_variant_init()`. Device-tree parsing adds ST/STM32 signal direction and clock polarity options.
- Dependencies: MMC core (`mmc_host_ops`, `mmc_request`, regulators, GPIO CD/WP, SDIO IRQ), AMBA bus, DMA engine, clocks, resets, pinctrl, runtime PM, delayed work. It depends heavily on register/struct definitions from `mmci.h`.
- Risks: heavy concurrency around `host->lock`; request lifecycle spans hard IRQ, threaded IRQ, delayed work, and runtime PM. Several quirks rely on register write timing (`mmci_reg_delay()`), busy-detect state transitions, and precise DMA unmap/error ordering. `mmci_ops` is a global static object mutated in probe paths (`card_busy`, `enable_sdio_irq`, `ack_sdio_irq`), which is easy to miss when studying behavior.
- Study notes: trace these paths first: `mmci_probe()` -> variant init -> `mmci_set_ios()` -> `mmci_request()` -> `mmci_start_command()` / `mmci_start_data()` -> `mmci_irq()`. Then compare how `variant_data` fields alter clock math, response encoding, IRQ routing, and busy handling.
