# Research: sources/bpf-next/drivers/infiniband/hw/mana/main.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/main.c`
- Purpose: provides most low-level resource management: PDs, ucontexts, doorbell pages, DMA regions, queues, mmap, EQs, adapter caps, and many device/query helpers.
- Key symbols/deps: `mana_ib_alloc/dealloc_pd`, `mana_ib_alloc/dealloc_ucontext`, `mana_ib_create/destroy_queue`, `mana_ib_gd_create_dma_region`, `mana_ib_query_*`, `mana_ib_create/destroy_eqs`, `mana_ib_gd_create/destroy_rnic_adapter`; depends heavily on GDMA request/response protocols and `ib_umem` iteration helpers.
- Risks/study notes: DMA-region creation is chunked across a first `CREATE_DMA_REGION` plus repeated `ADD_PAGES` messages, so ownership/error cleanup is subtle; several values are hard-coded or stubbed in this revision (`query_gid()` returns success without filling data, `query_port()` reports fixed width/speed semantics).
