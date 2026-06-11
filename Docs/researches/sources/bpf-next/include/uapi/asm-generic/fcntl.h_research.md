# Research: sources/bpf-next/include/uapi/asm-generic/fcntl.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/fcntl.h`
- Purpose: generic UAPI definitions for open flags, `fcntl` commands, lock commands, and `struct flock` layouts.
- Important symbols/config: defines `O_*`, `F_*`, `LOCK_*`, `F_OWNER_*`, `struct f_owner_ex`, `struct flock`, `struct flock64`; `O_SYNC` is deliberately composed from `__O_SYNC|O_DSYNC`; `F_GETLK64` block is conditioned on `__BITS_PER_LONG == 32 || defined(__KERNEL__)`.
- Dependencies/integration: core userspace ABI header for file opening and locking semantics.
- Risks/study notes: many macros are guarded with `#ifndef` to allow arch overrides; the `O_TMPFILE` construction deliberately breaks on old kernels rather than silently misbehaving.
