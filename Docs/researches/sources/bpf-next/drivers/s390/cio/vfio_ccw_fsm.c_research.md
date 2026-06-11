# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_fsm.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_fsm.c`
- Purpose: finite-state machine governing open/close, start/halt/clear requests, interrupt handling, and failure transitions for a vfio-ccw mediated device.
- Important symbols: `fsm_io_helper` issues `ssch`; `fsm_do_halt`/`fsm_do_clear` wrap `hsch`/`csch`; `fsm_io_request` parses userspace I/O requests, builds/prefetches the channel program, and starts I/O; `vfio_ccw_jumptable` maps `(state,event)` to actions.
- Dependencies: channel-program API from `vfio_ccw_cp.*`, low-level s390 subchannel instructions, tracepoints/debug macros, and `vfio_ccw_private` state.
- Integration role: sits between userspace region writes (`vfio_ccw_ops.c`) and hardware operations; driver interrupt paths feed `VFIO_CCW_EVENT_INTERRUPT` back into this FSM.
- Risks: correctness depends on state transitions such as `CP_PROCESSING` vs `CP_PENDING`; close/not-oper paths call `cp_free`, so repeated/free-after-free protection relies on `cp.initialized`; transport mode is explicitly rejected.
- Study notes: the most important path is `IDLE -> IO_REQ -> cp_init -> cp_prefetch -> ssch -> CP_PENDING -> INTERRUPT -> worker/free`.
