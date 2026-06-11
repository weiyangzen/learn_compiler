# Research: sources/bpf-next/fs/ntfs3/record.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/record.c`
- Purpose: MFT-record manipulation layer. It allocates, reads, validates, formats, mutates, and writes individual NTFS records and their embedded attributes.
- Important symbols/functions: `mi_read()` loads an MFT record and retries after expanding `$MFT` runs on `-ENOENT`; `mi_enum_attr()` is the main structural validator for attribute walks; `mi_find_attr()` does exact type/name/id lookup; `mi_format_new()` clones the prebuilt `sbi->new_rec` template; `mi_insert_attr()`, `mi_remove_attr()`, `mi_resize_attr()`, and `mi_pack_runs()` perform in-record surgery.
- Dependencies/integration: depends on `ntfs_read_bh`, `attr_load_runs_vcn`, `run_pack`, `ntfs_cmp_names`, and mount state from `ntfs_sb_info`; its validation results directly affect inode health via `_ntfs_bad_inode()`.
- Risks and study notes: this file is the main corruption gate. `mi_enum_attr()` enforces ordering, alignment, resident/nonresident invariants, and cluster-aligned sizes; fixup failures are tolerated by marking the record dirty, but logical corruption becomes `-EINVAL`; attribute insertion/removal relies on `memmove`, so off-by-one/size bugs here are high impact.
