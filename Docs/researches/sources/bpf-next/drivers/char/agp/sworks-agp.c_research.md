# Research: sources/bpf-next/drivers/char/agp/sworks-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/sworks-agp.c`
- Purpose: ServerWorks AGPGART driver for chipsets using a two-level GATT/page-directory structure and MMIO flush registers.
- Important symbols: `serverworks_page_map`, `serverworks_private`; page-map alloc/free helpers; `serverworks_create_gatt_table()` building page directory + per-table GATT pages; `serverworks_fetch_size()`, `serverworks_tlbflush()`, `serverworks_insert_memory()`, `serverworks_agp_enable()`.
- Dependencies: generic AGP page alloc/destroy helpers, x86 cache-attribute APIs, PCI MMIO/resource probing, and ServerWorks-specific memory-mapped control registers.
- Integration role: one of the few chipset drivers that cannot use generic GATT handling because hardware wants second-level GATT pages referenced from a page directory.
- Risks: multiple allocations and manual cleanup across page directory, scratch directory, and table array are easy to leak or partially initialize; code comments note missing posting flush in `serverworks_create_page_map()`; 64-bit BAR sanity checks simply disable AGP if upper bits are non-zero.
- Study notes: pay attention to the address macros `GET_PAGE_DIR_IDX()` and `GET_GATT_OFF()`; this file is primarily about address translation from aperture address to second-level GATT slot.
