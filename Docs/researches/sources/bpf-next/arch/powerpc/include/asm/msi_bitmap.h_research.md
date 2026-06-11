# Research: sources/bpf-next/arch/powerpc/include/asm/msi_bitmap.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/msi_bitmap.h`
- Purpose: abstract allocator for MSI hardware IRQ numbers backed by a bitmap.
- Important symbols/config: `struct msi_bitmap` carries OF node, bitmap memory, lock, IRQ capacity, and ownership of bitmap storage (`bitmap_from_slab`); APIs cover alloc/free/reserve and DT-based reservation.
- Dependencies/integration: tied to OF/device-tree and PowerPC IRQ numbering. It is embedded in `struct mpic` and likely other MSI-capable controllers to track hwirq space.
- Risks/study notes: reservation from DT means firmware-described preallocations matter; concurrency is explicit via `spinlock_t`.
