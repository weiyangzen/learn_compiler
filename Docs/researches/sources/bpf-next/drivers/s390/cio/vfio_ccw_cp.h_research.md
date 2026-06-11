# Research: sources/bpf-next/drivers/s390/cio/vfio_ccw_cp.h

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_cp.h`
- Purpose: public header for the channel-program translation subsystem.
- Important symbols: `CCWCHAIN_LEN_MAX` caps copied chain length at 256; `struct channel_program` owns the chain list, copied ORB, init flag, and temporary `guest_cp` buffer.
- Dependencies: includes s390 CIO/SCSW headers plus local `orb.h` and trace definitions.
- Integration role: shared contract between the translation implementation and the VFIO CCW state machine / device-private code.
- Risks: `guest_cp` ownership is external to `cp_init`/`cp_free`; callers must allocate it before use and preserve lifecycle ordering.
- Study notes: this header defines the abstraction boundary; all actual chain/page structures stay private in `vfio_ccw_cp.c`.
