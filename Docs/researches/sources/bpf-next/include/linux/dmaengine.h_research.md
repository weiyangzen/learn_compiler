# Research: sources/bpf-next/include/linux/dmaengine.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dmaengine.h`
Core DMAEngine API header defining the public transaction model: channel/device objects, descriptor lifecycle, capability masks, slave/interleaved/cyclic transfer templates, metadata modes, async completion, and helper wrappers. Important symbols include `struct dma_chan`, `struct dma_device`, `struct dma_async_tx_descriptor`, `struct dma_slave_config`, `enum dma_transaction_type`, `enum dma_ctrl_flags`, and many inline front ends such as `dmaengine_prep_slave_sg()`, `dmaengine_submit()`, `dmaengine_terminate_sync()`, and capability helpers. Dependencies are broad (`device`, `scatterlist`, `bitmap`, architecture page headers, config-gated async/DMA support); integration role is the common contract between DMA controller drivers and all in-kernel DMA clients. Risks/study notes: many ops are optional and wrappers return `NULL`/`-ENOSYS`, config guards materially change behavior, cookie status rules are subtle, metadata modes are mutually exclusive by design, repeat/load-EOT semantics are easy to misuse, and alignment/capability checks happen partly in helpers and partly in drivers.
