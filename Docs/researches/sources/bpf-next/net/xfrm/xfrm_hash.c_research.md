# Research: sources/bpf-next/net/xfrm/xfrm_hash.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_hash.c`
- Purpose: allocates and frees XFRM hash tables with memory strategy chosen by table size and `hashdist`.
- Important symbols: `xfrm_hash_alloc` and `xfrm_hash_free`.
- Dependencies: uses `kzalloc`, `vzalloc`, and page allocator APIs; relies on external `hashdist` policy.
- Integration role: shared utility for XFRM tables that may need contiguous pages for smaller allocations and vmalloc/vzalloc for large distributed ones.
- Risks/study notes: allocation/free path must match exactly on the same `sz` and `hashdist` assumptions; simple file, but worth pairing with callers that size/hash state and policy tables.
