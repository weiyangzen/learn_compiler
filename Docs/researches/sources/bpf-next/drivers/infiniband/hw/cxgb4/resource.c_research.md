# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/resource.c

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/resource.c`
- Purpose: crude resource manager for cxgb4 identifiers and memory pools: QIDs, PDIDs, TPT entries, SRQ indices, and generic-allocator-backed PBL/RQT/on-chip queue memory.
- Key symbols/configuration: `c4iw_init_resource()`, `c4iw_get_resource()`/`c4iw_put_resource()`, `c4iw_get_cqid()`/`c4iw_get_qpid()`, pool create/alloc/free/destroy functions for `pbl`, `rqt`, and `ocqp`, plus SRQ index alloc/free.
- Dependencies/integration: uses `c4iw_id_table_*` APIs, `gen_pool`, and per-ucontext `cqids`/`qpids` lists so CQ/QP IDs sharing the same doorbell page can be recycled together; stats are updated through `rdev->stats`.
- Risks/study notes: `c4iw_get_cqid()`/`c4iw_get_qpid()` can exit early on intermediate `kmalloc` failure after consuming a base QID, leaving partially populated alias lists; `c4iw_destroy_resource()` frees TPT/QID/PDID tables but the visible snippet does not free `srq_table`; pool create functions accept partial coverage and warn instead of failing hard, so “success” may still mean reduced capacity.
