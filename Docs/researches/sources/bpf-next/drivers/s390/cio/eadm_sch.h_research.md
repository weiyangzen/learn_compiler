# Research: sources/bpf-next/drivers/s390/cio/eadm_sch.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/eadm_sch.h`
- Purpose: private state definition for the EADM subchannel driver.
- Important symbols: `struct eadm_private`, `get_eadm_private`, `set_eadm_private`.
- Dependencies: needs `union orb` from `orb.h`, `struct subchannel`, completions, timers, and list support.
- Integration role: stored in `dev->drvdata` for EADM subchannels and shared by probe/start/IRQ/timeout code.
- Risks: `completion` is an external pointer with temporary stack-backed use in quiesce paths; lifetime must remain bounded by the wait protocol.
- Study notes: `__aligned(8)` matters because ORB and low-level I/O structures have alignment requirements.
