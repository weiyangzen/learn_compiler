# Research: sources/bpf-next/drivers/s390/scsi/zfcp_aux.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_aux.c`
- Purpose: module entry/exit, init-device parameter parsing, adapter/port allocation and teardown, low-memory pool setup, status-read refill scheduling, and core adapter/port object lifetime management for zfcp.
- Important symbols/configuration: module param `device`; caches `zfcp_fsf_qtcb_cache` and `zfcp_fc_req_cache`; `zfcp_adapter_enqueue()`, `zfcp_adapter_unregister()`, `zfcp_adapter_release()`, and `zfcp_port_enqueue()`.
- Dependencies: integrates with CCW, FC transport, workqueues, mempools, debugfs-style zfcp tracing, QDIO setup, ERP thread setup, and sysfs attribute groups from other zfcp units.
- Integration role: foundational constructor/destructor layer beneath the CCW driver and higher FC/SCSI logic.
- Risks: `zfcp_allocate_low_mem_buffers()` allocates several pools in sequence, so cleanup correctness is critical; `zfcp_free_low_mem_buffers()` visibly omits `adapter->pool.gid_pn_req`, suggesting a leak risk in this subset; `zfcp_adapter_enqueue()` collapses many failure cases to `ERR_PTR(-ENOMEM)`, losing original error detail.
- Study notes: `init_device=` supports boot-time auto-online/add-unit flow by parsing `busid,wwpn,lun` and driving existing runtime helpers.
