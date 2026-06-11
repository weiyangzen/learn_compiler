# Research: sources/bpf-next/drivers/s390/Makefile

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/s390/Makefile`
Purpose: Top-level build aggregation for S/390-specific driver directories.

Important symbols/configuration:
- `obj-y += cio/ block/ char/ crypto/ net/ scsi/ virtio/`

Dependencies:
- Kbuild directory inclusion only.

Integration role:
- Ensures the S/390 driver subtree pulls in the block layer containing DASD code discussed below.

Risks:
- No logic here; only directory composition.

Study notes:
- Useful as the entry point for understanding where S/390 driver subsystems are wired into the build.
