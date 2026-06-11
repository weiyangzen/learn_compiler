# Research: sources/bpf-next/include/scsi/sas_ata.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/sas_ata.h`
Purpose: conditional SAS-to-ATA bridge helpers for SATA devices attached through SAS. Important symbols are `dev_is_sata()` and the ATA-related reset/abort/command helpers plus exported `sas_ata_sdev_attr_group`. Dependencies are libata, libsas, and `CONFIG_SCSI_SAS_ATA`. Integration role: callers can compile against a stable API regardless of whether SAS ATA support is enabled; the `#else` branch supplies inert stubs. Risks/study notes: the stubbed-out disabled-config behavior silently returns false/0/no-op, so callers must not rely on side effects when the feature is absent; `dev_is_sata()` encodes exactly which `domain_device` types count as SATA-facing.
