# Research: sources/bpf-next/fs/quota/quota_v1.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quota_v1.c`
- **Purpose:** Old VFS quota format backend using fixed-position records indexed directly by raw ID.
- **Important symbols/config:** Conversion helpers `v1_stoqb`, `v1_qbtos`, `v1_disk2mem_dqblk`, `v1_mem2disk_dqblk`; backend ops `v1_read_dqblk`, `v1_commit_dqblk`, `v1_read_file_info`, `v1_write_file_info`, `v1_check_quota_file`; registered as `QFMT_VFS_OLD`.
- **Dependencies:** Depends on `quotaio_v1.h` disk layout, generic quota core registration, `dqstats`, `dq_data_lock`, and filesystem `quota_read/quota_write`.
- **Integration role:** Plug-in format module consumed by `dquot.c` through `quota_format_type` registration and `find_quota_format()`.
- **Risks:** Format uses architecture-dependent `unsigned long` times in `struct v1_disk_dqblk`, making disk ABI legacy-sensitive. `v1_check_quota_file()` tries to reject newer-format files heuristically. Only user/group magics are visible here; project quota support is absent.
- **Study notes:** Contrast this file with `quota_v2.c`: v1 is simple direct indexing with record `v1_dqoff(id)`, while v2 adds headers, block management, and tree lookup.
