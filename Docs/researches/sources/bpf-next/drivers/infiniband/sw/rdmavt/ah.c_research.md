# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.c`
Purpose: generic address-handle validation and lifecycle for `rdmavt`.

Important symbols: `rvt_check_ah()`, `rvt_create_ah()`, `rvt_destroy_ah()`, `rvt_modify_ah()`, `rvt_query_ah()`. The code validates port, rate, and GRH SGID index, then optionally defers to a driver callback.

Dependencies/integration: uses `struct rvt_dev_info` callbacks (`driver_f.check_ah`, `notify_new_ah`) and RDMA core AH helpers. This is reusable library logic layered over per-driver policy hooks.

Risks/study notes: allocation accounting is just a protected counter; the AH object itself is supplied by the RDMA core allocation path. Validation is intentionally shallow unless the lower driver overrides it.
