# Research: sources/bpf-next/drivers/dma/bestcomm/sram.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/sram.c`
- Purpose: Simple SRAM allocator used by BestComm for descriptors, task tables, contexts, and BD rings.
- Key symbols/config: singleton `struct bcom_sram *bcom_sram`; `bcom_sram_init()` maps the SRAM resource, creates an `rheap`, and currently attaches the whole zone; `bcom_sram_alloc()/free()` wrap `rh_alloc_align()`/`rh_free()` under a spinlock and return both virtual and physical addresses.
- Dependencies/integration/risk: depends on OF address translation, `request_mem_region()`, `ioremap()`, and `PPC_LIB_RHEAP`; integration role is foundational for every BestComm task and engine structure; notable study risk is that the code ignores any finer-grained region partitioning because `regaddr_p`/`psize` are hardwired to `NULL`/`0`, so all SRAM is treated as one allocator region.
