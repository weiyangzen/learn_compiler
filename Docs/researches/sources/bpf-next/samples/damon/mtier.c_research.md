# Research: sources/bpf-next/samples/damon/mtier.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/damon/mtier.c`
- Purpose: DAMON-based memory-tiering sample that promotes hot pages from node 1 to node 0 and demotes cold pages from node 0 to node 1.
- Key symbols: module params define physical ranges or auto-detection (`detect_node_addresses`, `node*_start_addr/end_addr`) and quota goals (`node0_mem_used_bp`, `node0_mem_free_bp`); `damon_sample_mtier_build_ctx()` constructs each `damon_ctx`, target region, and `damos` migration scheme.
- Dependencies/integration: uses physical-address DAMON ops (`DAMON_OPS_PADDR`), DAMOS migrate actions, quota goals, and young-page filters; maintains two contexts in `ctxs[2]`.
- Risks/study notes: no `module_exit`, so unload cleanup is absent in this sample; `damon_sample_mtier_init()` returns `0` even if start fails after clearing `enabled`, which masks load-time failure; address-range params must match actual NUMA layout if auto-detect is off.
