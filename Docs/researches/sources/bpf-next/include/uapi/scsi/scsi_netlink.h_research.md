# Research: sources/bpf-next/include/uapi/scsi/scsi_netlink.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/scsi/scsi_netlink.h`
- Purpose: Generic SCSI transport netlink UAPI for transport event broadcast and vendor messages between kernel and userspace.
- Important symbols/config: message type `SCSI_TRANSPORT_MSG`; FC event group `SCSI_NL_GRP_FC_EVENTS`; common header `struct scsi_nl_hdr`; version/magic/transport constants; vendor message `struct scsi_nl_host_vendor_msg`; vendor-ID encoding macros `SCSI_NL_VID_TYPE_*`; header initializer macro `INIT_SCSI_NL_HDR`.
- Dependencies: `<linux/netlink.h>` and `<linux/types.h>`.
- Integration role: base framing for transport-specific netlink families, with `scsi_netlink_fc.h` extending it for FC async events.
- Risks: ABI requires 64-bit alignment on headers/messages; userspace must honor `SCSI_NL_MSGALIGN`. Vendor ID is a tagged 64-bit format, not a plain numeric vendor code.
- Study notes: this file is transport-agnostic scaffolding. Focus on `scsi_nl_hdr` and vendor ID packing before reading FC-specific extensions.
