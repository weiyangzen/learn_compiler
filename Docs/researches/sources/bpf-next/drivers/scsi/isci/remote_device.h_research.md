# Research: sources/bpf-next/drivers/scsi/isci/remote_device.h

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_device.h`
- Purpose: public declaration of remote-device state, flags, not-ready reasons, reference helpers, and exported APIs for device discovery, start/stop, I/O, abort, and RNC coordination.
- Important symbols: `struct isci_remote_device`, `enum sci_remote_device_states`, `enum sci_remote_device_not_ready_reason_code`, `ISCI_REMOTE_DEVICE_START_TIMEOUT`, `isci_get_device()`, `isci_lookup_device()`, `isci_put_device()`, and the exported `sci_remote_device_*` / `isci_remote_device_*` prototypes.
- Configuration details: `REMOTE_DEV_STATES` macro generates both strings and enum values; `struct isci_remote_device` keeps both `isci_port` and `owning_port`, callback storage for abort-path resume, and bit definitions for state flags like `IDEV_GONE`, `IDEV_IO_READY`, and `IDEV_ABORT_PATH_ACTIVE`.
- Dependencies: includes libsas, `kref`, remote-node-context headers, and `port.h`; consumers are device, request, controller, and libsas integration code.
- Integration role: this header defines the boundary between higher-level discovery/abort logic and the underlying remote-device implementation in `remote_device.c`.
- Risks: visible API drift exists here too. There are two different `sci_remote_device_suspend` declarations: one taking `(struct isci_host *, struct isci_remote_device *)` and one taking `(struct isci_remote_device *, enum sci_remote_node_suspension_reasons)`. Only the latter matches the implementation in `remote_device.c`, so the former appears stale/conflicting. As in `port.h`, duplicate pointer fields (`isci_port`, `owning_port`) make invariants less obvious.
- Study notes: use this file to understand flag meanings and legal states before tracing the implementation; many correctness checks in `remote_device.c` are state-gated through these enums.
