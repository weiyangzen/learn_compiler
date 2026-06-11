# Research: sources/bpf-next/drivers/s390/cio/device.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/device.h`
Purpose: device-state-machine declarations and shared device-layer interfaces.

- Important symbols: `enum dev_state` and `enum dev_event`; `dev_fsm_event()` dispatches through `dev_jumptable` and updates IRQ stats based on state; `dev_fsm_final_state()` defines the stable states used by many waits.
- API surface: recognition/online/offline/sense/verify/disband/STLCK helpers, internal request hooks, timeout/recovery hooks, CMF retry helpers, and `dev_attr_cmb_enable`.
- Dependencies: `io_sch.h` and `asm/ccwdev.h`; relies on fields in `ccw_device_private` referenced throughout implementation files.
- Integration role: shared contract between ccw bus code, CMF, and state-machine-specific implementation units not shown here.
- Risks: state/event tables are external and correctness depends on matching these enums exactly.
- Study notes: `DEV_STATE_CMFCHANGE` and `DEV_STATE_CMFUPDATE` explain the wait/retry logic in `cmf.c`; internal CCW request APIs here map directly to `ccwreq.c`.
