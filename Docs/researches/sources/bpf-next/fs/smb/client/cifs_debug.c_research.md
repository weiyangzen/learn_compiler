# Research: sources/bpf-next/fs/smb/client/cifs_debug.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_debug.c`
- Purpose: CIFS debug/procfs support, plus assorted dump helpers and runtime tunables.
- Important symbols/configuration: `cifs_dump_mem()` and `cifs_dump_mids()` are low-level dump helpers; proc show handlers expose `DebugData`, `open_files`, `open_dirs`, `Stats`, booleans like `cifsFYI`, `traceSMB`, `LinuxExtensionsEnabled`, `LookupCacheEnabled`, security flags, and mount parameter metadata; `cifs_debug_dirs_proc_write()` can invalidate all cached dirs when written `0`.
- Dependencies: seq_file helpers, procfs, many global CIFS lists/counters/locks, DFS/SMB Direct/SWN optional hooks, and mount parameter table `smb3_fs_parameters`.
- Integration role: primary observability and live-tuning surface for the CIFS client in `/proc/fs/cifs/*`.
- Risks: show functions walk deep global object graphs under multiple locks and can become contention points; writable proc knobs mutate global behavior and security policy at runtime; `cifs_security_flags_proc_write()` must preserve consistency between MAY/MUST flags manually.
- Study notes: `open_dirs` exposes the cached-dir subsystem’s per-tcon and per-entry accounting, making this file a useful map for how directory caching is expected to behave.
