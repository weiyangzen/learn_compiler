# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_raid.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_raid.h`
- Purpose: defines Integrated RAID action messages, RAID passthrough SCSI I/O, and a mailbox command path.
- Important symbols: `MSG_RAID_ACTION_REQUEST/REPLY`, action enums (`MPI_RAID_ACTION_*`), action-data flag/mask defines, `MPI_RAID_VOL_INDICATOR`, `MSG_SCSI_IO_RAID_PT_REQUEST/REPLY`, and `MSG_MAILBOX_REQUEST/REPLY`.
- Dependencies: uses common scalar types and scatter-gather unions `SGE_SIMPLE_UNION`/`SGE_IO_UNION`; `IOCLogInfo` interpretation can come from SAS log headers for IR-originated errors.
- Integration role: operational control surface for creating/deleting/enabling volumes, changing rates/settings, taking physdisks online/offline, and device firmware update mode. RAID passthrough bridges normal SCSI framing to a specific physical disk behind a RAID abstraction.
- Risks: `ActionDataWord` is overloaded by action type, so callers must pair each action with the correct bit semantics. Status comes from both `ActionStatus` and `IOCStatus`; treating only one as authoritative would lose detail.
- Study notes: the file is mostly command ABI, not RAID metadata layout. `MSG_MAILBOX_*` looks like a generic escape hatch for firmware-specific commands and likely needs external command-format knowledge.
