# Research: sources/bpf-next/drivers/mmc/host/mmci.h

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mmci.h`
- Purpose: shared MMCI register map, bit definitions, variant abstraction, host state structure, and cross-file hooks for the base MMCI driver plus Qualcomm/STM32 extensions.
- Important symbols/configuration: register offsets (`MMCIPOWER`, `MMCICOMMAND`, `MMCIDATACTRL`, `MMCISTATUS`, STM32 IDMA registers), IRQ masks, ST/QCOM/STM32 register extensions, and `NR_SG`. `MMCI_PINCTRL_STATE_OPENDRAIN` names the required pinctrl state for variants without hardware open-drain control.
- Key abstractions: `struct variant_data` captures per-controller hardware behavior; `struct mmci_host_ops` provides pluggable callbacks for DMA, register programming, busy completion, and voltage switch hooks; `struct mmci_host` holds runtime state, cached register values, DMA state, and PIO iterators.
- Dependencies/integration: included by `mmci.c`, `mmci_qcom_dml.c`, and `mmci_stm32_sdmmc.c`. Conditional declarations under `CONFIG_DMA_ENGINE`, `CONFIG_MMC_QCOM_DML`, and `CONFIG_MMC_STM32_SDMMC` control which helpers are externally supplied.
- Risks: many variant flags are semantically dense and affect multiple code paths indirectly; e.g. `datactrl_first`, `busy_timeout`, `explicit_mclk_control`, `reversed_irq_handling`, and `dma_lli`. Misreading a flag here leads to wrong conclusions in `mmci.c`.
- Study notes: treat `variant_data` as the contract for the whole subsystem. Most “why does this branch exist?” questions in `mmci.c` resolve back to one of these fields.
