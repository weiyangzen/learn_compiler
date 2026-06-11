# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.h`
- Purpose: central internal header for the `ionic` RDMA driver: constants, core object definitions, inline casts/helpers, and cross-file function declarations.
- Important symbols/config: queue/count knobs (`IONIC_EQ_DEPTH`, `IONIC_AQ_COUNT`, `IONIC_MAX_RD_ATOM`, `IONIC_CQ_GRACE`), sentinel metadata values (`IONIC_META_LAST`, `IONIC_META_POSTED`), and object structs `ionic_ibdev`, `ionic_cq`, `ionic_vcq`, `ionic_qp`, `ionic_mr`, `ionic_counter_stats`.
- Integration role: defines how RDMA core objects are embedded in driver-private objects and how control path, datapath, admin path, and stats share state. Lock placement is visible here: `cq->lock`, `qp->sq_lock`, `qp->rq_lock`.
- Dependencies: pulls in RDMA core headers, the user ABI header `rdma/ionic-abi.h`, NIC register/API headers, plus local queue/resource/firmware/config headers.
- Risks: this header codifies many invariants consumed across files, especially queue metadata, flush list membership, and xarray ownership. Changes here are high blast-radius. There is also a duplicated `#define IONIC_SPEC_HIGH 8`.
- Study notes: use this file as the object glossary while reading the `.c` files. The function declarations also reveal missing modules in this prompt, especially `ionic_controlpath.c` and `ionic_admin.c`.
