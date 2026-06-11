# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr_iw_cm.h

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr_iw_cm.h`
- **Purpose:** Small declaration header for the iWARP CM entry points exported to the rest of QEDR.
- **Important symbols/configuration:** Prototypes for `qedr_iw_connect`, listen create/destroy, accept/reject, QP ref helpers, and `qedr_iw_get_qp`.
- **Dependencies / integration / risks / study notes:** Depends on `rdma/iw_cm.h`; this is the narrow interface consumed by device-op setup in `main.c` and by other QEDR code that needs iWARP-specific hooks.
