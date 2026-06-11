# Research: sources/bpf-next/fs/ubifs/Makefile

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/ubifs/Makefile`
- Purpose: build manifest for UBIFS.
- Important symbols/configuration: always-built core objects plus conditional `crypto.o`, `xattr.o`, `auth.o`.
- Integration role: shows authentication support lives in `auth.c`, and budgeting/commit are always part of core UBIFS.
- Study notes: useful entry map for subsystem decomposition.
