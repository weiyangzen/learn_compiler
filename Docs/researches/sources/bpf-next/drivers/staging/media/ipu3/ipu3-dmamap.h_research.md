# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.h

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.h`
Purpose: declarations for the CSS/IMGU DMA mapping helper layer.

Important symbols/configuration:
- Declares allocation/free, SG map/unmap, and subsystem init/exit entry points.

Dependencies:
- Depends on `struct imgu_device`, `struct scatterlist`, and `struct imgu_css_map` being visible to includers.

Integration role:
- Consumed by CSS runtime and pool management to abstract device-visible memory creation.

Risks:
- Minimal wrapper header; no obvious local issues beyond include-order dependence for `struct imgu_css_map`.

Study notes:
- Pair this header with `ipu3-css-pool.h` and `ipu3-mmu.h` to understand the memory stack.
