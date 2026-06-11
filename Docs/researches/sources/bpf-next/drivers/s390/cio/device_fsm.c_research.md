# Research: sources/bpf-next/drivers/s390/cio/device_fsm.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/device_fsm.c`
- Purpose: core CCW device finite-state machine for recognition, online/offline transitions, timeout handling, path verification triggers, and interrupt delivery policy.
- Important symbols: `ccw_device_timeout`, `ccw_device_set_timeout`, `ccw_device_recognition`, `ccw_device_online`, `ccw_device_offline`, `ccw_device_verify_done`, `ccw_device_kill_io`, and the global `dev_jumptable[NR_DEV_STATES][NR_DEV_EVENTS]`.
- Dependencies: tightly coupled to `ccw_device_private`/`io_subchannel_private` from `io_sch.h`, request helpers from `device_id.c`/`device_pgid.c`/status code, low-level CIO helpers like `cio_enable_subchannel`, `cio_update_schib`, `cio_cancel_halt_clear`, and driver callbacks (`notify`, `path_event`, `handler`).
- Integration role: this is the dispatch hub that translates hardware events (`NOTOPER`, interrupt, timeout, verify) into state-specific actions and cross-calls recognition, PGID verify, basic sense completion, and driver notification paths.
- Risks: many state transitions depend on packed flag bits (`donotify`, `doverify`, `fake_irb`, `pgroup`, `mpath`) and lock discipline around `cdev->ccwlock`; fake IRB queuing during verify and delayed verify after sense/interrupts are subtle and easy regression points.
- Study notes: read this with `io_sch.h` open for state/flag layout, then pair with `device_status.c` for IRB accumulation and `device_pgid.c`/`device_id.c` for the request-backed states referenced by `ccw_device_request_event`.
