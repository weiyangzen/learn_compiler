# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.h

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.h`
Purpose: defines the DMA map object and fixed-size ring pool used across CSS parameter/buffer management.

Important symbols/configuration:
- `IPU3_CSS_POOL_SIZE` is `4`.
- `struct imgu_css_map` stores buffer size, CPU VA, IOVA/DMA address, and backing pages.
- `struct imgu_css_pool` stores four `{ param, valid }` entries plus `last`.

Dependencies:
- Uses kernel types like `dma_addr_t`, `struct page`, `bool`, `u32`.

Integration role:
- Shared by CSS core, parameter code, and DMA mapping helpers as the common representation for mapped firmware-visible memory.

Risks:
- Header guard name `__IPU3_UTIL_H` is generic and not obviously tied to this file.
- `imgu_css_pool_last()` prototype names the second parameter `last`, but implementation uses it as an index distance `n`; minor naming mismatch.

Study notes:
- `imgu_css_map` is the foundational memory handle for almost every firmware-facing object in this subset.
