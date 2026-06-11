# Research: sources/bpf-next/drivers/dma/dma-axi-dmac.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/dma-axi-dmac.c`
- Purpose: DMAengine driver for Analog Devices AXI-DMAC soft IP, supporting uni-directional slave DMA, cyclic, interleaved, SG, and peripheral DMA vector transfers.
- Key symbols/config: `axi_dmac_chan` caches hardware capabilities and alignment rules; `axi_dmac_desc`/`axi_dmac_sg` manage coherent HW descriptor rings; `axi_dmac_detect_caps()` probes register behavior to discover SG, 2D, cyclic, partial-transfer, and address-width support; prep paths split buffers into aligned SGs and can build cyclic loops in software or hardware.
- Dependencies/integration/risk: depends on `virt-dma`, ADI version registers/macros, OF child-channel metadata for old cores, and coherent DMA descriptors; integration role is a feature-rich reference driver that bridges hardware queue semantics to DMAengine cookies/callbacks/residue; visible risks include complex cyclic-to-EOT transition logic, partial-transfer bookkeeping, and a suspicious `kfree(desc)` in `axi_dmac_prep_peripheral_dma_vec()` on validation failure that bypasses `axi_dmac_free_desc()` and would leak the coherent HW descriptor allocation.
