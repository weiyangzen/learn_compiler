# Research: sources/bpf-next/include/linux/io-pgtable.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io-pgtable.h`
- Purpose: public IOMMU page-table abstraction layer between IOMMU drivers and backend page-table format implementations.
- Important symbols/config: `enum io_pgtable_fmt` enumerates supported formats; `struct io_pgtable_cfg` captures quirks, page-size bitmap, address sizes, TLB callbacks, optional custom alloc/free hooks, and format-private config unions; `struct io_pgtable_ops` exposes `map_pages`, `unmap_pages`, `iova_to_phys`, optional walk and dirty-tracking; `struct io_pgtable_init_fns` advertises per-format alloc/free/caps.
- Dependencies/integration/risks/study notes: depends on `linux/iommu.h`; it is the glue between generic IOMMU code and format backends like ARM LPAE/v7s/Mali/Apple DART. Risks are quirk-heavy behavior (`IO_PGTABLE_QUIRK_*`), backend-specific support for custom allocators, and strict expectations around nonblocking TLB callbacks. Study the distinction between external `io_pgtable_ops` and internal `struct io_pgtable`.
