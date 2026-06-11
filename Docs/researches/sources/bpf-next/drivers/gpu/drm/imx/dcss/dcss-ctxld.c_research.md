# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-ctxld.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-ctxld.c`
- Purpose: double-buffered context-loader engine for batching register writes into DB/SB_HP/SB_LP DMA contexts and kicking them atomically.
- Important symbols: `struct dcss_ctxld`, context sizes, `dcss_ctxld_enable()`, `dcss_ctxld_kick()`, `dcss_ctxld_write*()`, `dcss_ctxld_suspend()/resume()`, IRQ handler.
- Dependencies: DMA-coherent memory, raw MMIO, IRQ handling, spinlocks, callbacks into DPR/scaler and disable callback into DCSS core.
- Integration role: central write-combining mechanism for DCSS hardware programming; other submodules enqueue register/value pairs here instead of writing registers directly.
- Risks: fixed context capacities can overflow and only `WARN_ON`; suspend waits for pending flush completion with timeout; DB/SB layout and context swapping are intricate and concurrency-sensitive.
- Study notes: `dcss_ctxld_enable()` only arms the loader; actual hardware enable happens in `dcss_ctxld_kick()` when not already `in_use`.
