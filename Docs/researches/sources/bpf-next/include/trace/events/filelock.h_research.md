# Research: sources/bpf-next/include/trace/events/filelock.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/filelock.h`
- Purpose: tracepoints for POSIX locks, flock locks, and leases, exposing lock contexts, acquisition/removal, lease break/unblock, and conflict checks.
- Important symbols/config: `show_fl_flags` and `show_fl_type`; `filelock_lock` and `filelock_lease` event classes; concrete events like `posix_lock_inode`, `fcntl_setlk`, `break_lease_*`, `generic_add_lease`, `leases_conflict`.
- Dependencies/integration: depends on VFS inode/file lock structures (`file_lock`, `file_lease`, `file_lock_context`, `file_lock_core`) and inode refcounts/readcounts. It is tied directly to `fs/locks.c` style lock management.
- Risks/study notes: many fields are pointer-valued (`fl`, blocker, owner, ctx) and useful mainly for correlation, not stable identity; lock ranges/endpoints are trace-visible and user tooling may parse them. Study lock vs lease templates separately because their lifetimes and semantics differ.
