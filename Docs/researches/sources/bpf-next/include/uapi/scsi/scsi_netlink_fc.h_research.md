# Research: sources/bpf-next/include/uapi/scsi/scsi_netlink_fc.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/scsi_netlink_fc.h`
- Purpose: FC-specific extension of the generic SCSI netlink interface for asynchronous transport events emitted kernel-to-userspace.
- Important symbols/config: FC message type `FC_NL_ASYNC_EVENT`; `FC_NL_MSGALIGN`; payload struct `fc_nl_event` containing timestamp, vendor ID, host number, event metadata, and either inline `event_data` or a flexible byte payload.
- Dependencies: `<linux/types.h>` and `<scsi/scsi_netlink.h>`.
- Integration role: transport-specific event container used on top of `scsi_nl_hdr` for FC asynchronous notifications.
- Risks: payload is union-based and length-delimited by `event_datalen`; callers must interpret vendor-unique payloads out of band. Struct is explicitly 64-bit aligned to match netlink ABI expectations.
- Study notes: small header, but it shows the standard Linux UAPI pattern of reusing a generic netlink header and attaching transport-specific body fields.
