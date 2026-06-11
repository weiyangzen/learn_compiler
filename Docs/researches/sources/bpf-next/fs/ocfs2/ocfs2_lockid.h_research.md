# Research: sources/bpf-next/fs/ocfs2/ocfs2_lockid.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/ocfs2_lockid.h`
Purpose: defines OCFS2 lock ID encoding and lock-type taxonomy for distributed lock manager resources.

Important symbols/configuration:
- Lock name format comments: type char + padding + 16-hex blkno + 8-hex generation.
- `OCFS2_LOCK_ID_MAX_LEN`, `OCFS2_LOCK_ID_PAD`, `OCFS2_DENTRY_LOCK_INO_START`.
- `enum ocfs2_lock_type` covers meta, data, super, rename, rw, dentry, open, flock, quota, NFS sync, orphan scan, refcount, trim-fs.
- `ocfs2_lock_type_char()` and `ocfs2_lock_type_string()` map enum values to wire/display identifiers.
- `ocfs2_lock_type_strings[]` is the human-readable table.

Dependencies:
- Used by lock resource code via `struct ocfs2_lock_res` in `ocfs2.h`.

Integration role:
- Supports cluster lock naming/debugging across metadata and namespace operations.
- Rename/dentry/orphan-scan lock types directly matter to `namei.c` flows.

Risks:
- Lock name encoding is part of cluster protocol expectations; type character changes would be breaking.
- `ocfs2_lock_type_strings[]` is a global static definition in a header, so each includer gets its own copy; acceptable for `static`, but notable.

Study notes:
- The distinction between `Rename`, `Dentry`, and `Open` locks is important when reading OCFS2 namespace code.
