# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr_iw_cm.c

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr_iw_cm.c`
- **Purpose:** iWARP connection-management bridge between QED firmware callbacks and Linux `iw_cm`, covering connect/listen/accept/reject, route/MAC resolution, event translation, and endpoint/QP lifetime management.
- **Important symbols/configuration:** `qedr_iw_ep`, `qedr_iw_listener`, `qedr_iw_event_handler`, `qedr_iw_connect`, `qedr_iw_create_listen`, `qedr_iw_accept`, disconnect worker `qedr_iw_disconnect_worker`, and xarray-based `qedr_iw_load_qp`.
- **Dependencies / integration / risks / study notes:** Uses IPv4/IPv6 routing and neighbor APIs, the device workqueue `iwarp_wq`, `iw_cm_id` refcount hooks, and QED `iwarp_*` ops; integrates only when `IS_IWARP(dev)`. Notable risk: `qedr_addr4_resolve()` / `qedr_addr6_resolve()` can return success even when neighbor resolution is only kicked asynchronously and no valid MAC was copied, so connection setup correctness depends on lower-layer expectations.
