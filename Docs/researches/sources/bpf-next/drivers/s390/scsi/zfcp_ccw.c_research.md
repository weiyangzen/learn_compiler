# Research: sources/bpf-next/drivers/s390/scsi/zfcp_ccw.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_ccw.c`
- Purpose: CCW bus binding for zfcp, including online/offline transitions, hotplug notifications, shutdown, and adapter refcount helpers.
- Important symbols/configuration: `zfcp_ccw_driver`; `zfcp_ccw_adapter_by_cdev()` / `zfcp_ccw_adapter_put()` serialize `kref` access under `zfcp_ccw_adapter_ref_lock`; `zfcp_ccw_activate()` coordinates reopen and port scan timing.
- Dependencies: depends on adapter lifecycle helpers from `zfcp_aux.c`, ERP logic, FC scan helpers, request-list helpers, and the CCW common I/O layer.
- Integration role: bus-facing control plane that instantiates and drives zfcp adapters in response to CIO events.
- Risks: removal/offline paths walk and splice port/unit lists under locks, so ordering is subtle; several notify events trigger asynchronous ERP shutdown/reopen and rely on external workers to converge cleanly.
- Study notes: `zfcp_ccw_set_online()` intentionally forces a port scan even when normal auto-rescan policy might suppress one.
