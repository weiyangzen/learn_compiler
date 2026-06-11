# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_nl.h

Source group: `group-003227-f018fe94f249`
Grouped report: `Docs/researches/groups/group-003227-f018fe94f249_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nl.h`
- Purpose: defines event-mask constants and payload structs for lpfc driver-to-userspace/transport notifications.
- Important symbols/configuration: `FC_REG_*` masks enumerate link, RSCN, CT, dump, temperature, ELS, fabric, SCSI, board, and adapter events; `FC_REG_EVENT_MASK` is the aggregate accepted set.
- Payload ABI: headers like `lpfc_rscn_event_header`, `lpfc_els_event_header`, `lpfc_fabric_event_header`, `lpfc_scsi_event_header`, `lpfc_board_event_header`, `lpfc_adapter_event_header`, and `temp_event` describe raw event payload layout. Flexible array `rscn_payload[]` indicates variable-sized RSCN messages.
- Dependencies/integration: consumers elsewhere in lpfc can fill these structs and pass them through FC transport/netlink-style event plumbing; the file is pure schema/ABI surface with no behavior.
- Risks/study notes: these are wire-format-like definitions, so field order and widths matter. Temperature constants are duplicated verbatim in the file, which is harmless for preprocessing but a maintenance smell. Endianness is not encoded in the structs, so producers/consumers must agree on host-order handling.
