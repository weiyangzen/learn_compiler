# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.c

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.c`
Purpose: allocates CPU-visible buffers, maps them into the IPU3 IOVA space through the driver MMU, and manages SG mappings.

Important symbols/configuration:
- `imgu_dmamap_alloc_buffer()` allocates zeroed page arrays, preferring higher-order allocations when possible.
- `imgu_dmamap_alloc()` allocates IOVA space, allocates backing pages, MMU-maps them page by page, then `vmap`s them for CPU access and fills `struct imgu_css_map`.
- `imgu_dmamap_free()` unmaps IOVA, `vunmap`s CPU VA, and frees backing pages.
- `imgu_dmamap_map_sg()` maps an external scatterlist into an IOVA range without creating a CPU VA mapping.
- `imgu_dmamap_init()`/`exit()` set up the Linux `iova_domain`.

Dependencies:
- Uses Linux IOVA APIs plus the IPU3 MMU wrapper in `ipu3-mmu.h`.
- Stores results in `struct imgu_css_map` from `ipu3-css-pool.h`.

Integration role:
- Common allocation/mapping substrate for firmware binaries, parameter blocks, ABI buffers, aux frames, and pooled runtime params.

Risks:
- `imgu_dmamap_alloc()` maps pages incrementally; failures require careful rollback and do free/unmap, but any future edits here must preserve that ordering.
- Uses `vmap(..., VM_USERMAP, PAGE_KERNEL)` for kernel access; cacheability and performance choices are hardware-sensitive.
- `imgu_dmamap_map_sg()` assumes page alignment except possibly the final segment length.

Study notes:
- This is not generic DMA API usage; it builds a private IOVA space backed by the IPU3 MMU.
