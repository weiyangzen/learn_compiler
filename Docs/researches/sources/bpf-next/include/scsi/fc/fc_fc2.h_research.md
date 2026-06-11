# Research: sources/bpf-next/include/scsi/fc/fc_fc2.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/fc/fc_fc2.h`
- Purpose: on-wire structures and status bits for Fibre Channel sequence and exchange status blocks.
- Important symbols: packed `struct fc_ssb` and `struct fc_esb`; `SSB_ST_*` and `ESB_ST_*` bit definitions capture active/abnormal/retransmit/error-policy state.
- Dependencies/integration: protocol metadata likely consumed by FC exchange/recovery logic in libfc or drivers.
- Risks: both structs are explicitly non-naturally aligned and size-sensitive (`FC_SSB_SIZE`, `FC_ESB_SIZE`), so direct casting/packing assumptions matter.
- Study notes: treat this as FC-FS wire ABI. The bitfields are more important than the accessors because no helpers are provided here.
