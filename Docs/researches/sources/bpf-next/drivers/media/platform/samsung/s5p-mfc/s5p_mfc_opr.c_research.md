# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.c

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.c`
Top-level hardware-operations dispatcher plus shared DMA-buffer allocation helpers. `s5p_mfc_init_hw_ops()` and `s5p_mfc_init_regs()` select the v5 or v6+ backend, while `s5p_mfc_alloc_priv_buf()`/`release_priv_buf()` and `s5p_mfc_alloc_generic_buf()`/`release_generic_buf()` manage coherent memory either from a reserved bitmap-backed pool (`dev->mem_virt`) or directly via `dma_alloc_coherent()`. Integration role is the bridge between generic MFC logic and version-specific register programming. Risks: buffer layout assumes page-granular sizing/alignment, `mem_ctx` must match the bank/base arrays correctly, and the reserved-pool path is sensitive to bitmap accounting correctness.
