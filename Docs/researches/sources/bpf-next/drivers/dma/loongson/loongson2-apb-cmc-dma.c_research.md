# Research: sources/bpf-next/drivers/dma/loongson/loongson2-apb-cmc-dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/loongson/loongson2-apb-cmc-dma.c`
- Purpose: Loongson-2 chain multi-channel DMA driver for memory/device SG and cyclic transfers, with separate per-channel IRQ lines and both OF/ACPI DMA controller registration.
- Important symbols/configuration: channel register set `CCR/CNDTR/CPAR/CMAR`; descriptor type `loongson2_cmc_dma_desc` with embedded SG request array; core functions `loongson2_cmc_dma_start_transfer`, `loongson2_cmc_dma_handle_chan_done`, `loongson2_cmc_dma_tx_status`; match/config tables for `ls2k0300` and `ls2k3000`.
- Dependencies/integration/risk/study notes: depends on optional clock, OF or ACPI DMA routing, `virt-dma`, and per-channel platform IRQs; integrates controller-specific stream bits via OF args or ACPI filter setup; risks include stateful mutation of `lchan->chan_reg.ccr`, a leak path in `prep_slave_sg()` on early `set_xfer_param()` failure, and the apparent typo `dmaenginem_async_device_register`.
