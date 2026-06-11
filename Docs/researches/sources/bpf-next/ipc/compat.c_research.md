# Research: sources/bpf-next/ipc/compat.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/compat.c`
- Purpose: 32-bit compatibility marshaling for SysV IPC permission structures.
- Important symbols/config: `get_compat_ipc64_perm`, `get_compat_ipc_perm`, `to_compat_ipc64_perm`, `to_compat_ipc_perm`; uses `SET_UID`/`SET_GID` for legacy truncating conversion.
- Dependencies: usercopy APIs, compat type definitions, and IPC permission structs from kernel headers.
- Integration role: helper layer consumed by compat paths in `msg.c`, `sem.c`, and `shm.c`.
- Risks: ABI translation is intentionally partial here, only moving uid/gid/mode/key/seq fields; mistakes would silently corrupt cross-arch syscall behavior.
- Study notes: read alongside the compat syscall implementations to see which structure version each path uses.
