# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_trace.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_trace.h`
- Purpose: tracepoint declarations for major vfio-ccw events.
- Important symbols: `TRACE_EVENT` blocks for `vfio_ccw_chp_event`, `vfio_ccw_fsm_async_request`, `vfio_ccw_fsm_event`, `vfio_ccw_fsm_io_request`.
- Dependencies: `cio.h` for `struct subchannel_id`, Linux tracepoint macros.
- Integration role: instrumentation layer for debugging state transitions, async commands, channel-path state changes, and I/O request failures.
- Risks: `vfio_ccw_fsm_io_request` stores a `char *errstr` pointer in trace data; here it is used with string literals, which is safe, but the ABI assumes lifetime stability.
- Study notes: good entry for understanding intended observability and the main state-machine milestones.
