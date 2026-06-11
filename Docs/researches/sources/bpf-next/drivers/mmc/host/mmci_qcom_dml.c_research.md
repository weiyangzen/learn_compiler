# Research: sources/bpf-next/drivers/mmc/host/mmci_qcom_dml.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mmci_qcom_dml.c`
- Purpose: Qualcomm-specific MMCI extension for DML/BAM-backed DMA. It overrides generic MMCI host ops to configure an extra DML block around the standard DMA-engine transfer.
- Important symbols/configuration: DML register block starts at `DML_OFFSET` (`0x800`). `qcom_dma_setup()` initializes producer/consumer logical pipe sizes and pipe IDs from DT `dmas`/`dma-names`; `qcom_dma_start()` programs DML differently for read vs write and then relies on `mmci_dmae_start()`.
- Dependencies: requires the base MMCI DMA-engine helpers from `mmci.c`/`mmci.h`, DT DMA phandles (`of_parse_phandle_with_args`), and a MMCI variant with `.qcom_dml = true` so `qcom_variant_init()` is used.
- Integration role: installs `qcom_variant_ops`, mainly changing DMA setup/start and `get_datactrl_cfg()` (`blksz << 4` instead of `mmci_dctrl_blksz()`), while reusing generic DMA prep/finalize/error callbacks.
- Risks: DML setup fails closed to `-EINVAL` if either pipe index is missing; BAM/DML register programming order matters, enforced with `wmb()`. The code assumes DT `tx`/`rx` naming matches DML pipe indexing.
- Study notes: compare `qcom_dma_setup()` and `qcom_dma_start()` against generic `mmci_dmae_*` to see the exact Qualcomm delta; most logic is additive, not a full fork.
