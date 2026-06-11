# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.c

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.c`
- Purpose: the main verbs implementation for `bnxt_re`: device/port queries, GID management, PD/AH/SRQ/QP/CQ/MR/MW/ucontext lifecycle, send/recv posting, CQ polling, mmap, flow steering, and MAD processing.
- Important symbols: device query helpers (`bnxt_re_query_device`, `bnxt_re_query_port`), resource constructors/destructors (`bnxt_re_alloc_pd`, `bnxt_re_create_qp`, `bnxt_re_create_cq`, `bnxt_re_reg_user_mr`, etc.), WQE builders (`bnxt_re_build_send_wqe`, `_rdma_wqe`, `_atomic_wqe`, `_reg_wqe`), completion translators, and QP1 shadow-path handlers for GSI traffic.
- Dependencies: broad RDMA core surface, Linux networking/address utilities, heavy `qplib` reliance for all HW objects, and local debugfs/stats/device headers. Behavior is strongly conditioned by chip generation, firmware capability flags, and user-context capabilities.
- Integration role: this is the user/kernel ABI implementation layer for `bnxt_re`. It translates IB verbs semantics into `qplib` structures and hardware commands, manages user memory mappings, and converts CQEs/MADs back to RDMA core formats.
- Risks: several visible error-path sharp edges exist. `bnxt_re_create_user_cq()` returns after toggle-page allocation failure without visibly destroying the already-created HW CQ or decrementing NQ load. `bnxt_re_resize_cq()` mutates `qplib_cq.sg_info` and `dpi` transiently and depends on careful rollback. Debug/compatibility behavior differs substantially for GSI, raw Ethernet, legacy chips, and variable-WQE users. The QP1 shadow-QP path is intricate and tightly coupled to CQE header formats.
- Study notes: the file is organized by verbs object class. Two recurring patterns matter when studying it: capability-driven branching (`_is_*_supported`, chip-gen checks) and “shadow” resources for special cases such as QP1/GSI and fence MWs on older hardware.
