# Research: sources/bpf-next/include/trace/events/tegra_apb_dma.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/tegra_apb_dma.h`
- Purpose: exposes Tegra APB DMA tracepoints for transaction status, completion callbacks, and ISR entry.
- Important symbols/config: `tegra_dma_tx_status`, `tegra_dma_complete_cb`, `tegra_dma_isr`; channel name is stored with `__string(chan, dev_name(&dc->dev->device))`; residue uses `-1` as a sentinel when `state` is absent.
- Dependencies/integration: tied to `dmaengine` types and device-model naming; intended for debugging the Tegra DMA driver’s runtime behavior.
- Risks/study notes: the ISR print format includes a newline in `TP_printk`, which is atypical but harmless in generated format strings; callback `ptr` is opaque and only useful for correlation, not decoding.
