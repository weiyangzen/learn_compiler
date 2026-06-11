# Research: sources/bpf-next/samples/vfs/test-fsmount.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/test-fsmount.c`
- Purpose: minimal demo of the fd-based mount API sequence `fsopen` -> `fsconfig` -> `fsmount` -> `move_mount`.
- Important symbols: inline syscall wrappers for `fsopen`, `fsmount`, `fsconfig`, `move_mount`; `E_fsconfig` wraps configuration errors by draining mount messages via `check_messages()`/`mount_error()`.
- Dependencies/integration: depends on raw mount syscalls from `<linux/mount.h>`/`<linux/unistd.h>`. Hardcodes an AFS source string and attaches the created mount at `/mnt`.
- Risks/study notes: this is environment-dependent and privileged. It assumes AFS support and a writable `/mnt`; no cleanup/unmount logic is provided. Good sample for the fscontext error-message stream semantics.
