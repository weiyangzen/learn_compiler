# Research: sources/bpf-next/drivers/scsi/aic7xxx/aiclib.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aiclib.h`
- Purpose: small shared utility/header layer with SCSI sense structures, disk geometry helper, byte extraction helper, and PCI ID-table construction macros.
- Important symbols/config: `struct scsi_sense`, `struct scsi_sense_data`, `aic_sector_div()`, `scsi_4btoul()`, `ID_C`, `ID2C`, `ID16`.
- Dependencies/integration: used by both runtime driver code and PCI ID table construction; sense struct is referenced in autosense handling and IU parsing.
- Risks/study notes: mixes protocol structs and build-time macros; `aic_sector_div()` depends on kernel `sector_div` calling convention and mutates the `capacity` argument copy.
