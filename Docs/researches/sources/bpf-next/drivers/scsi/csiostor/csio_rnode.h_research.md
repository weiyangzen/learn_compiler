# Research: sources/bpf-next/drivers/scsi/csiostor/csio_rnode.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_rnode.h`
- Purpose: remote-node public definitions, including rnode events, stats, roles, structure layout, and exported APIs.
- Important symbols/config: event enum `csio_rn_ev`, role flags `CSIO_RNFR_*`, `struct csio_rnode_stats`, main `struct csio_rnode`, access macros `csio_rn_flowid`, `csio_rn_wwpn`, `csio_rnode_to_lnode`.
- Dependencies: `csio_defs.h` and types pulled indirectly through included headers in users.
- Integration role: gives lnode, SCSI, and transport code a stable interface for inspecting rnode identity/state and invoking registration, event handling, and device-loss cleanup.
- Risks: like lnode, `struct csio_rnode` is stateful and multi-context. Fields such as `rdev_entry`, `host_cmpl_q`, and `role` are meaningful only under specific state/lock conditions.
- Study notes: use this header as a compact summary of what an rnode owns: firmware identity, FC identity, transport object, completion backlog, and state-machine stats.
