# Research: sources/bpf-next/fs/nfs/nfs4file.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4file.c`
Purpose: NFSv4 file operations table and VFS-facing file helpers, including v4.2 copy/seek/fallocate/clone plumbing and SSC registration.

Important symbols/configuration:
- `nfs4_file_open` handles cached-positive-dentry reopen with `open_context` setup and stale-dentry fallback via `-EOPENSTALE`.
- `nfs4_file_flush` coordinates writeback and delegation-aware close semantics.
- Under `CONFIG_NFS_V4_2`:
  - `nfs4_copy_file_range` / `__nfs4_copy_file_range` prefer server-side copy and fall back to `splice_copy_file_range`.
  - `nfs4_file_llseek` prefers NFS `SEEK_HOLE`/`SEEK_DATA` via `nfs42_proc_llseek`.
  - `nfs42_fallocate` maps VFS fallocate modes to `allocate`, `deallocate`, `zero_range`.
  - `nfs42_remap_file_range` uses `nfs42_proc_clone`.
  - `__nfs42_ssc_open` / `__nfs42_ssc_close` and register/unregister helpers expose server-side copy client ops.
- `nfs4_file_operations` is the VFS integration point.

Dependencies:
- Generic NFS file ops and open-context helpers.
- NFSv4.2 procedure layer in `nfs42proc.c`.
- NFS server-side copy common hooks via `nfs42_ssc_register`.

Integration role: this file is where VFS operations become NFSv4 or NFSv4.2 RPC-backed behavior. It is the main caller of copy/clone/seek/fallocate procedures in this subset.

Risks:
- Copy path contains nuanced fallback rules: same-server requirement, inter-server `COPY_NOTIFY`, sync/asynchronous threshold based on `rsize`, retry on `-EAGAIN`.
- SSC pseudo-open fabricates open state from server-provided stateid; that path is easy to misuse if state invariants change.
- Clone path has alignment constraints from `clone_blksize` and explicit page-cache truncation requirements.

Study notes: start with `nfs4_file_operations`, then follow each v4.2 function into `nfs42proc.c`.
