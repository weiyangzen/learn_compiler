# Research: sources/bpf-next/fs/smb/client/cached_dir.h

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cached_dir.h`
- Purpose: public structure and API definitions for CIFS cached directory handles and per-directory cached dirent state.
- Important symbols/configuration: `struct cached_fid` holds lease state, SMB fid, dentry, refcount, work items, and embedded `smb2_file_all_info`; `struct cached_dirents` tracks per-open dirent cache validity and accounting; `struct cached_fids` is the per-tcon cache container with active and dying lists plus aggregate counters; `is_valid_cached_dir()` requires both `time` and `has_lease`.
- Dependencies: CIFS core types (`cifs_fid`, `cifs_tcon`, `cifs_fattr`, `smb2_file_all_info`) and workqueue/refcount/list primitives.
- Integration role: shared contract between cache implementation and the rest of the client. The counters exposed here are later surfaced in debug output.
- Risks: comments document lock requirements only for list access, not for all field mutations; `file_all_info` must remain last because of its flexible-array-member ancestry; validity is lease-based, so callers must not treat mere presence on a list as safe.
- Study notes: module-wide byte accounting is exported via `cifs_dircache_bytes_used`.
