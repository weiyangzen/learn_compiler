# Research: sources/bpf-next/fs/quota/quota_v2.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quota_v2.c`
- **Purpose:** Newer VFS quota format backend supporting v2 revision 0 and 1 using the shared quota tree.
- **Important symbols/config:** Versioned serializers `v2r0_*` and `v2r1_*`; header/info readers `v2_read_header`, `v2_read_file_info`, `v2_write_file_info`; IO methods `v2_read_dquot`, `v2_write_dquot`, `v2_release_dquot`, `v2_get_next_id`. Registers `QFMT_VFS_V0` and `QFMT_VFS_V1`.
- **Dependencies:** Uses `quota_tree.c` for storage, `quotaio_v2.h` for on-disk structs, `dqio_sem` for quota-file serialization, and generic quota registration from `dquot.c`.
- **Integration role:** Supplies the format-specific half of the v2 quota system: file validation, quota-file metadata loading, and record encoding/decoding. The shared tree handles placement and lookup.
- **Risks:** On-disk sanity checks are critical: file size vs block count, free-block/free-entry ranges, and version matching. Version 0 vs 1 changes size limits and field widths. `dqi_priv` allocation/lifetime must stay synchronized with `free_file_info`.
- **Study notes:** Read with `quota_tree.c` side by side. The main conceptual split is: this file knows record format and global quota-file headers; the tree code knows placement and traversal.
