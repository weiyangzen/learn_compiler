# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_drv.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_drv.c`
- Purpose: top-level `vfio_ccw` css driver/module entry, subchannel probe/remove/shutdown handling, shared workqueue/cache setup, and interrupt-to-workqueue handoff.
- Important symbols: globals `vfio_ccw_work_q` and the `kmem_cache` regions back userspace-visible VFIO regions; `vfio_ccw_sch_quiesce` performs cancel/halt/clear plus disable; `vfio_ccw_sch_io_todo` finalizes IRB handling and frees channel programs on terminal solicited interrupts.
- Dependencies: css/subchannel core, mediated device APIs, s390 interrupt classes (`isc_register`), debug facility, and the FSM entrypoint `vfio_ccw_fsm_event`.
- Integration role: binds to non-QDIO I/O subchannels, registers the mdev parent, and converts low-level subchannel/chpid events into CRWs, FSM events, or userspace eventfd signals.
- Risks: quiesce/disable sequencing relies on lock dropping and deferred work flushes; unsolicited interrupts or shutdown races fall back to re-disabling the subchannel; allocation failure during module init unwinds through shared global resources.
- Study notes: this file is the device-driver shell around the lower-level FSM and VFIO ops; state transitions themselves live elsewhere.
