# Research: sources/bpf-next/drivers/scsi/aic7xxx/scsi_message.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/scsi_message.h`
- Purpose: constants for classic parallel SCSI message bytes and extended negotiation options.
- Important symbols/config: queue tag messages, identify-message helpers, WDTR/SDTR/PPR lengths, PPR option bits like `MSG_EXT_PPR_DT_REQ`, `MSG_EXT_PPR_QAS_REQ`, `MSG_EXT_PPR_IU_REQ`.
- Dependencies/integration: used by negotiation/setup code in `aic7xxx_osm.c` and PCI/core logic when setting width/period/DT options.
- Risks/study notes: this is protocol vocabulary only; actual support is uneven, and `aic7xxx_osm.c` explicitly warns that IU/QAS setters are disabled because lower layers do not really support them.
