# Research: sources/bpf-next/drivers/crypto/ccp/sfs.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sfs.h`
- Purpose: internal types for SFS support.
- Important symbols: `struct sfs_misc_dev`, packed `struct sfs_command` with extended-command header plus embedded first-page buffer and flexible payload area, and `struct sfs_device`.
- Dependencies/integration: couples SFS to PSP extended mailbox headers and SEV HV-fixed memory handling.
- Risks: `struct sfs_command` layout is firmware-facing; the flexible array assumes the backing allocation is much larger than one page.
- Study notes: the split between `buf[]` and `sfs_buffer[]` mirrors SFS commands where the first page holds control/status and the following area holds firmware payload.
