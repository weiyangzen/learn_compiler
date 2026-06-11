# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.h

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.h`
- Purpose: type definitions and prototypes for the verbs layer.
- Important symbols: wrapper structs for all verbs objects (`bnxt_re_pd`, `bnxt_re_ah`, `bnxt_re_srq`, `bnxt_re_qp`, `bnxt_re_cq`, `bnxt_re_mr`, `bnxt_re_mw`, `bnxt_re_ucontext`, `bnxt_re_flow`), fence support structs, mmap entry types, and helpers like `bnxt_re_init_depth()` and `bnxt_re_is_var_size_supported()`.
- Dependencies: depends on qplib structure definitions such as `bnxt_qplib_qp`, `bnxt_qplib_cq`, `bnxt_qplib_mrw`, and on RDMA core object types.
- Integration role: defines the in-memory overlay between RDMA core objects and Broadcom-specific state. Every verbs callback in `ib_verbs.c` relies on these container layouts.
- Risks: helper semantics are user-visible. `bnxt_re_init_depth()` rounds to power-of-two unless the ucontext opted out, and `bnxt_re_is_var_size_supported()` changes queue layout selection for both user and kernel consumers.
- Study notes: the header makes the layering explicit: each RDMA object embeds the generic `ib_*` object first, then the driver-private `qplib_*` object, plus driver bookkeeping like locks, mmap entries, or shadow/QP1 state.
