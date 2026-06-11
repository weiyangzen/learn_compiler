# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.h

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.h`
Purpose: public MMU geometry and mapping API for the IPU3 driver.

Important symbols/configuration:
- Defines page size via `IPU3_PAGE_SHIFT` / `IPU3_PAGE_SIZE`.
- `struct imgu_mmu_info` exposes only aperture bounds, hiding private page-table internals.
- Declares init/exit/suspend/resume and map/unmap helpers.

Dependencies:
- Uses `dma_addr_t`, `phys_addr_t`, and scatterlist/device forward declarations.

Integration role:
- Consumed by the DMA mapping layer as the MMU abstraction boundary.

Risks:
- API is thin and low-level; callers are responsible for alignment and size correctness.

Study notes:
- This header intentionally exposes geometry plus verbs, not implementation details; the real behavior is in `ipu3-mmu.c`.
