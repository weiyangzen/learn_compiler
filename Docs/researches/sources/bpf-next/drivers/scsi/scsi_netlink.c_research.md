# Research: sources/bpf-next/drivers/scsi/scsi_netlink.c

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_netlink.c`
- Purpose: minimal kernel-side netlink endpoint for SCSI transport messages on `NETLINK_SCSITRANSPORT`.
- Important symbols: exported global `scsi_nl_sock`; receive handler `scsi_nl_rcv_msg()`; lifecycle hooks `scsi_netlink_init()` and `scsi_netlink_exit()`.
- Validation path: the receiver checks netlink header size, type `SCSI_TRANSPORT_MSG`, SCSI netlink header `version`/`magic`, `CAP_SYS_ADMIN`, and payload length before dispatching.
- Integration role: this is wired into subsystem startup via `scsi_priv.h`; messages are intended to be routed by transport id and message type, but only the generic `SCSI_NL_TRANSPORT` branch exists here and vendor dispatch is still unresolved (`-ESRCH`).
- Risks/study notes: functionality is intentionally skeletal; unknown transports yield `-ENOENT`, and even the known transport path does not locate a real driver. ACKs are sent on error or `NLM_F_ACK`, so userspace gets protocol feedback even though message handling is mostly unimplemented.
