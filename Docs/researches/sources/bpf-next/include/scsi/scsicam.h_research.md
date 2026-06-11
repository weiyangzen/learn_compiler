# Research: sources/bpf-next/include/scsi/scsicam.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsicam.h`
Purpose: small CAM/BIOS geometry helper API for disk partitioning/HDIO compatibility. Important symbols are `scsicam_bios_param()`, `scsi_partsize()`, and `scsi_bios_ptable()`. Dependencies are just `gendisk` and sector geometry types. Integration role: legacy geometry translation support for block devices backed by SCSI. Risks/study notes: this is a narrow compatibility layer; behavior depends entirely on implementations not shown here.
