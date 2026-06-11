# Research: sources/bpf-next/include/rdma/mr_pool.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/mr_pool.h`
- Purpose: interface for a queue-pair-associated memory-region pool.
- Important symbols: `ib_mr_pool_get`, `ib_mr_pool_put`, `ib_mr_pool_init`, `ib_mr_pool_destroy`.
- Dependencies: `rdma/ib_verbs.h`, especially `struct ib_qp`, `struct ib_mr`, and `enum ib_mr_type`.
- Integration role: supports fast reuse of MRs, likely for FRMR/FastReg-style workflows where repeated allocate/free is too expensive.
- Risks: pool ownership is externalized through a caller-provided `list_head`, so locking/lifetime discipline is not encoded here.
- Study notes: this header is intentionally minimal; the interesting part is that the pool is tied to a QP and can allocate integrity-aware MRs via `max_num_meta_sg`.
