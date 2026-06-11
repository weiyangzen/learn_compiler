# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_cq.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_cq.c`
- Purpose: CQ consumer-side logic: translate internal CQEs into RDMA core `ib_wc` completions and flush CQ contents.
- Important symbols/configuration: `map_wc_opcode[]` and `map_cqe_status[]` convert SIW opcodes/statuses to RDMA verbs values; `siw_reap_cqe()` is the main poll primitive; `siw_cq_flush()` drains all CQEs.
- Dependencies/integration: consumes `struct siw_cq` and `struct siw_cqe` from `siw.h`; used by polling and destroy/flush flows in `siw_verbs.c`.
- Risks: user-mapped CQ memory is treated as potentially malicious, so opcode/status are range-checked before table indexing. Kernel/user CQ handling diverges, especially around invalidation metadata and `base_qp` references.
- Study notes: useful for understanding completion semantics, especially how user-visible CQ memory differs from kernel-only CQE handling.
