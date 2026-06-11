# Research: sources/bpf-next/fs/quota/quotaio_v2.h

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quotaio_v2.h`
- **Purpose:** On-disk definitions for v2 quota headers, info block, and revisioned quota records.
- **Important symbols/config:** `V2_INITQMAGICS`, `V2_INITQVERSIONS`, `struct v2_disk_dqheader`, `struct v2r0_disk_dqblk`, `struct v2r1_disk_dqblk`, `struct v2_disk_dqinfo`, plus layout constants `V2_DQINFOOFF` and `V2_DQBLKSIZE_BITS`.
- **Dependencies:** Used by `quota_v2.c`; tree layout is complemented by `quota_tree.h`.
- **Integration role:** Encodes the persistent ABI for modern quota files and revisions.
- **Risks:** Revision 0 and 1 differ materially in width of quota fields; callers must match serializer to header version.
- **Study notes:** `v2r0` mixes 32-bit limits with 64-bit usage/timers; `v2r1` expands limits/inode counts to 64-bit.
