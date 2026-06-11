# Research: sources/bpf-next/fs/ext4/fast_commit.h

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/fast_commit.h`
- Purpose: defines the on-disk fast-commit ABI and the in-kernel replay/tracking state used by `fast_commit.c`.
- Important symbols/configuration: TLV tag constants `EXT4_FC_TAG_*`, `EXT4_FC_SUPPORTED_FEATURES`, wire structs `ext4_fc_tl`, `ext4_fc_head`, `ext4_fc_add_range`, `ext4_fc_del_range`, `ext4_fc_dentry_info`, `ext4_fc_inode`, `ext4_fc_tail`, plus status and ineligibility enums.
- Dependencies: shared format contract with `e2fsprogs/lib/ext2fs/fast_commit.h`; the header explicitly requires byte-identical copies. Kernel-only parts depend on VFS namesnapshots, list heads, and ext4 block types.
- Integration role: this is the format boundary between commit-time encoding and replay-time decoding. The enums also feed stats/reporting (`fc_ineligible_reason_count`) and trace/debug helpers like `tag2str`.
- Risks: any layout drift from userspace tooling or between kernel copies would break replay/inspection. Flexible-array payload structs mean callers must validate lengths precisely before interpreting data.
- Study notes: treat this header as the fast-commit ABI reference. `tag2str` is also a quick guide to semantic categories, though the displayed names are somewhat user-facing rather than exact constant names.
