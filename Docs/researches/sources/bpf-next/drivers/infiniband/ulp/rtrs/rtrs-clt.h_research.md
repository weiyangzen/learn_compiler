# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt.h`
- Purpose: client-private declarations for session/path/request/state/stat structures plus sysfs/stats function prototypes.
- Important symbols:
  `enum rtrs_clt_state`, `enum rtrs_mp_policy`, `struct rtrs_clt_sess`, `struct rtrs_clt_path`, `struct rtrs_clt_io_req`, `struct rtrs_permit`, `struct rtrs_clt_con`.
- Key layout details:
  `rtrs_clt_sess` holds RCU-protected `paths_list`, per-CPU round-robin cursor `pcpu_path`, permit storage/bitmap, reconnect policy, sysfs device, and multipath policy.
  `rtrs_clt_path` holds connection state, request array, remote buffers, reconnect work items, stats, and cached HCA metadata.
- Dependencies:
  includes `linux/device.h` plus protocol/common transport internals from `rtrs-pri.h`.
- Integration role:
  shared contract between `rtrs-clt.c`, stats/sysfs code, and any trace/helpers needing client-private structures.
- Risks:
  many fields are touched from softirq/workqueue/process context; the header itself documents little locking, so readers must infer synchronization from `.c`.
- Study notes:
  understand `permit_size()`/`get_permit()` because permits include caller PDU tail space and index directly into per-path request slots.
