# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hem.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hem.c`
Purpose: manages HEM (Hardware Entry Memory) allocation, multi-hop base-address tables, and MTT-style hierarchical mappings.

Important symbols: `hns_roce_check_whether_mhop()` decides whether a table type uses multi-hop addressing from device caps. `hns_roce_calc_hem_mhop()` computes l0/l1/l2 indices. `hns_roce_table_get()/put()/find()` allocate, program, release, and locate HEM chunks for both direct and multi-hop modes. `hns_roce_init_hem_table()/cleanup_hem_table()` size and tear down the table metadata. The second half of the file builds region-based BA trees via `hns_roce_hem_list_request()`, `release()`, and `find_mtt()`.

Dependencies: `hns_roce_device.h`, `hns_roce_hem.h`, `hns_roce_common.h`, hardware ops `set_hem`/`clear_hem`, DMA coherent allocations, list/mutex/refcount primitives.

Integration role: core memory-translation infrastructure used by QP/CQ/MR/SRQ resource tables and by MTR setup.

Risks/study notes: this is one of the highest ABI-sensitivity areas; chunk sizing, hop counts, and BA linking must match hardware exactly. Multi-hop cleanup logic tries to clear hardware only when sibling chunks are absent; bugs here could leak DMA pages or leave stale hardware pointers. `cond_resched()` calls show very large MTT trees are expected.
