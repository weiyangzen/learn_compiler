# Research: sources/bpf-next/fs/overlayfs/export.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/export.c`
- Purpose: overlayfs exportfs/NFS-handle encode/decode logic, including lower-vs-upper FH selection, connectability checks, ancestor copy-up for decodable lower handles, and reconstruction of overlay dentries from real dentries or index entries.
- Important symbols: `ovl_check_encode_origin()`, `ovl_connect_layer()`, `ovl_dentry_to_fid()`, `ovl_encode_fh()`, `ovl_lookup_real_inode()`, `ovl_lookup_real_ancestor()`, `ovl_lookup_real()`, `ovl_fh_to_dentry()`, `ovl_export_operations`, `ovl_export_fid_operations`.
- Dependencies/integration: relies on indexdir/origin xattrs, copy-up, lower-layer metadata, inode cache lookup, and FH encoding from `copy_up.c`.
- Risks/study notes: encode can trigger copy-up as a side effect to guarantee future decode; `fh_to_parent()` is intentionally unsupported and warns to use `no_subtree_check`; the connectable-layer logic is one of the more subtle overlayfs invariants because redirects and non-indexed uppers constrain whether lower file handles can be decoded back into connected overlay dentries.
