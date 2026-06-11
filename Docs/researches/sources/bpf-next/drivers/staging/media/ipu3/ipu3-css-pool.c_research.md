# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.c

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.c`
Purpose: implements a tiny circular pool of DMA-backed parameter buffers so CSS can keep multiple in-flight parameter sets and auxiliary blobs without reallocating on every frame.

Important symbols/configuration:
- `imgu_css_dma_buffer_resize()` frees/reallocates a DMA map if the existing allocation is too small.
- `imgu_css_pool_init()` preallocates `IPU3_CSS_POOL_SIZE` entries; `size == 0` creates logical slots with null mappings.
- `imgu_css_pool_get()` advances to the next slot and marks it valid; `imgu_css_pool_put()` undoes that reservation.
- `imgu_css_pool_last()` fetches the `n`th most recent valid map, returning a static zeroed `null_map` if absent.

Dependencies:
- Uses `imgu_dmamap_alloc()` / `imgu_dmamap_free()` from `ipu3-dmamap.c`.
- Relies on pool/layout definitions from `ipu3-css-pool.h`.

Integration role:
- Used heavily by `imgu_css_set_parameters()` and pipeline init/cleanup to manage rolling parameter sets, GDC tables, obgrid blobs, and late-bound ISP memories.

Risks:
- `imgu_css_pool_get()` always recycles the oldest slot with no reference counting; correctness depends on firmware no longer needing overwritten entries.
- `imgu_css_dma_buffer_resize()` destroys the old buffer before allocating the new one; resize failure loses previous contents.

Study notes:
- The pool is a simple ring, not a general allocator. The design assumes a bounded number of in-flight CSS parameter blobs.
