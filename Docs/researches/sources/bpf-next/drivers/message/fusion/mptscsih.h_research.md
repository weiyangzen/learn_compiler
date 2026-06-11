# Research: sources/bpf-next/drivers/message/fusion/mptscsih.h

Source group: `group-002283-8855a68c4720`
Grouped report: `Docs/researches/groups/group-002283-8855a68c4720_research.md`

## `sources/bpf-next/drivers/message/fusion/mptscsih.h`
- Purpose: public/private header for the generic Fusion MPT SCSI host layer. It exposes scan/DV result codes, internal-command flags, queue-depth constants, the `INTERNAL_CMD` format, and exported function prototypes used by personality drivers such as `mptsas.c`.
- Important symbols/configuration: `MPT_SCANDV_*` completion codes; `MPT_ICFLAG_*` internal-command flags including `PHYS_DISK` and `TAGGED_CMD`; queue constants `MPT_SCSI_CMD_PER_DEV_HIGH/LOW`, `MPT_SCSI_CMD_PER_LUN`, `MPT_SCSI_MAX_SECTORS`; default setup knobs `MPTSCSIH_DOMAIN_VALIDATION`, `MPTSCSIH_PT_CLEAR`; `typedef INTERNAL_CMD`.
- Dependencies: MPT core types (`MPT_ADAPTER`, `MPT_SCSI_HOST`, `MPT_FRAME_HDR`, `EventNotificationReply_t`) plus Linux SCSI/PCI types.
- Integration role: this is the interface consumed by `mptsas.c` for generic queueing, reset/error handling, device setup/teardown, RAID-component lookup, host attributes, and running-command flushes.
- Risks: several macros encode policy rather than just types, so behavior is partly compile-time-fixed; `physDiskNum` is stored in a `u8` with comments implying sentinel use, which is easy to misuse; exported API surface is broad, so callers must obey locking and lifecycle assumptions defined only in `.c`.
- Study notes: use this header as the map of what `mptsas.c` inherits from the generic SCSI layer; the most important contracts are `mptscsih_qcmd`, task-management/reset helpers, RAID helper queries, and the host attribute group.
