# Research: sources/bpf-next/drivers/dma/owl-dma.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/owl-dma.c`
Actions Semi Owl SoC DMA driver using `virt-dma`, with multiple virtual channels multiplexed onto a smaller set of physical channels and linked-list descriptors allocated from a DMA pool.

- Important symbols/config:
  `struct owl_dma_lli` stores the hardware link-list entry plus pool metadata.
  `struct owl_dma_txd` wraps a `virt_dma_desc` and owns an LLI list; it can represent normal or cyclic transfers.
  `struct owl_dma_pchan` models hardware channels; `struct owl_dma_vchan` models dmaengine-visible channels and slave config.
  `llc_hw_ctrla()` / `llc_hw_ctrlb()` convert register-style mode/interrupt bits into descriptor words.
- Dependencies/integration:
  DT properties `dma-channels` and `dma-requests` size physical vs virtual channel counts; `owl_dma_of_xlate()` maps a request cell to a `drq`.
  Exposes memcpy, slave SG, cyclic, config, pause/resume, terminate, and uses `of_dma_controller_register()`.
- Risks:
  Visible probable bug: `owl_dma_pause_pchan()` and `owl_dma_resume_pchan()` call `pchan_writel()` with swapped register/value arguments.
  Capability declaration looks inconsistent: `DMA_SLAVE` is set, but `directions` only advertises `DMA_MEM_TO_MEM`.
  `clk_prepare_enable(od->clk);` in probe ignores the return value.
  Physical-channel allocation is first-free scan under a controller lock; there is no fairness or reservation policy beyond that.
- Study notes:
  Transfer splitting is frame-based (`OWL_DMA_FRAME_MAX_LENGTH`) and each SG element becomes one LLI.
  IRQ handling is two-level: global pending bits are cleared first, then each active `vchan` completes or chains to the next descriptor.
