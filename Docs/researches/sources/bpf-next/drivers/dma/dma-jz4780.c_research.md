# Research: sources/bpf-next/drivers/dma/dma-jz4780.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/dma-jz4780.c`
- Purpose: Ingenic JZ47xx/XBurst DMA controller driver implementing memcpy, slave SG, and cyclic transfers with descriptor blocks interpreted by hardware.
- Key symbols/config: `jz4780_dma_hwdesc` matches the HW ABI (`dcm/dsa/dta/dtc`); `jz4780_dma_desc` wraps a dma-pool block of descriptors; SoC behavior is parameterized by `jz4780_dma_soc_data` flags such as `PROGRAMMABLE_DMA`, `PER_CHAN_PM`, and `BREAK_LINKS`; `jz4780_dma_setup_hwdesc()` derives transfer width/burst encoding from addresses, lengths, and slave config.
- Dependencies/integration/risk: integrates with `virt-dma`, per-SoC DT matches, optional legacy DT control-register offset handling, and OF DMA xlate with transfer-type arguments; study the cyclic workaround where callback-enabled cyclic lists are deliberately unlinked and resubmitted one period at a time, plus the IRQ path’s handling of false positives, halt/address errors, and per-channel clock gating.
