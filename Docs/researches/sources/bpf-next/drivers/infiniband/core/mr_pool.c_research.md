# Research: sources/bpf-next/drivers/infiniband/core/mr_pool.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/mr_pool.c`
- Purpose: simple MR pool helpers for QP-scoped memory region reuse.
- Important symbols/config:
  - `ib_mr_pool_get`/`put` pop and return `ib_mr` objects from caller-provided lists under `qp->mr_lock`, while maintaining `qp->mrs_used`.
  - `ib_mr_pool_init` bulk-allocates either normal MRs or integrity MRs depending on `enum ib_mr_type`.
  - `ib_mr_pool_destroy` deregisters and frees all pooled MRs.
- Dependencies:
  - Public verbs APIs from `rdma/ib_verbs.h` and pool declarations from `rdma/mr_pool.h`.
  - Relies on `struct ib_qp` owning `mr_lock`, `mrs_used`, and list nodes in `struct ib_mr`.
- Integration role:
  - Utility layer for upper RDMA code that wants amortized MR allocation cost without embedding pool logic itself.
- Risks:
  - Pool list ownership is entirely external; misuse of the same list from multiple contexts can corrupt the pool.
  - Destroy path drops the spinlock around `ib_dereg_mr`, so callers must ensure no concurrent pool users remain.
- Study notes:
  - The code is intentionally minimal; most semantics come from `struct ib_qp` and whichever subsystem chooses to maintain the pool list.
