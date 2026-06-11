# Research: sources/bpf-next/drivers/scsi/csiostor/csio_rnode.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_rnode.c`
- Purpose: remote-node lifecycle and state machine. It matches firmware-discovered remote ports to persistent driver objects, validates parameters, registers/unregisters FC transport rports, and reacts to login/logout/device-loss events.
- Important symbols/logic: rnode states `csio_rns_uninit/ready/offline/disappeared`; firmware-event map `fwevt_to_rnevt`; lookup helpers by flowid/WWPN/port ID; deduplication logic `csio_confirm_rnode()` and `csio_rn_dup_flowid()`; parameter validation `csio_rn_verify_rparams()`; transport handoff `__csio_reg_rnode()` and `__csio_unreg_rnode()`.
- Dependencies: lnode ownership, rnode mempool from `csio_hw`, FC/FCoE wire definitions, SCSI cleanup helpers, and transport registration functions declared in `csio_rnode.h`.
- Integration role: firmware `FW_RDEV_WR` events reach lnode code, which hands the remote device entry to this file. This code decides whether the event belongs to an existing rnode, a relogin, or a new remote port, then drives SCSI target visibility.
- Risks: matching semantics are subtle and mix flowid, WWPN, port ID, and special-case well-known addresses. Incorrect matching could alias two remote ports or leak stale ones. State transitions also assume transport unregister happens before freeing and that aborted I/O cleanup is synchronized.
- Study notes: read `csio_confirm_rnode()` carefully; it is the core identity-reconciliation logic. Then read the rnode SM to see how link and PRLI/login events alter visibility.
