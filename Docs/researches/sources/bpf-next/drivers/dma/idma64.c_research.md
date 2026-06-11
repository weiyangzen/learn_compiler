# Research: sources/bpf-next/drivers/dma/idma64.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idma64.c`
Core driver for Intel integrated 64-bit DMA, using `virt-dma` plus hardware linked-list items allocated from a DMA pool. Main paths are controller power/control (`idma64_off()/on()`), per-channel setup and launch (`idma64_chan_init()`, `idma64_chan_start()`), IRQ-driven completion/error handling, SG descriptor construction into chained `struct idma64_lli`, and platform-driver registration with suspend/resume hooks. Integration role is a slave-DMA engine for platform devices exposing the iDMA64 register set. Risks center on LLP/residue reconstruction (`idma64_active_desc_size()`), descriptor ownership split between software objects and DMA-pooled LLIs, and the hardcoded two-channel assumption (`IDMA64_NR_CHAN`).
