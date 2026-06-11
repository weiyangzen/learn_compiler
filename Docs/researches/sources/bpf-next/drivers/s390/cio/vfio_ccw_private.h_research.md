# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_private.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_private.h`
- Purpose: shared private definitions for the vfio-ccw implementation.
- Important symbols: `struct vfio_ccw_private` aggregates VFIO device state, userspace-visible regions, eventfds, pending channel program, deferred work, and FSM state; enums `vfio_ccw_state` and `vfio_ccw_event`; `vfio_ccw_fsm_event` inline dispatcher.
- Dependencies: Linux VFIO/mdev/eventfd/workqueue/completion infrastructure, s390 CRW/debug/CSS headers, and channel-program definitions.
- Integration role: common internal contract across driver init, FSM, VFIO ops, and trace/debug code.
- Risks: many subsystems mutate fields in this struct; lock/ownership discipline is spread across files (`io_mutex`, subchannel spinlock, workqueue context, eventfd lifetime).
- Study notes: this header is the quickest map of the vfio-ccw module architecture and data ownership.
