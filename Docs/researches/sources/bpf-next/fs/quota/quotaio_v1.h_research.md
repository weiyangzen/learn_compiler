# Research: sources/bpf-next/fs/quota/quotaio_v1.h

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quotaio_v1.h`
- **Purpose:** On-disk structure and constants for the legacy quota format.
- **Important symbols/config:** Grace defaults `MAX_IQ_TIME`, `MAX_DQ_TIME`; disk record `struct v1_disk_dqblk`; offset macro `v1_dqoff(UID)`.
- **Dependencies:** Consumed by `quota_v1.c`.
- **Integration role:** Defines the legacy quota file ABI used by the v1 backend.
- **Risks:** `unsigned long` timer fields are explicitly architecture-size-dependent, which is a legacy format hazard.
- **Study notes:** The format is array-indexed by ID, unlike the tree-based v2 format.
