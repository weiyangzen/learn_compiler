# Research: sources/binutils-gdb/libiberty/pex-unix.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-unix.c`
- Purpose: Unix/UWIN/VMS backend for `pex`, with several child-launch strategies (`spawnve`, `posix_spawn`, or `vfork`+`exec`) plus wait/time accounting and pipe support.
- Important symbols/configuration: exported `pex_init`; callback table `funcs`; `pex_wait`; backend callbacks for open/write/close/wait/pipe/fdopen/cleanup; helper routines `save_and_install_fd` and `restore_fd`. Major compile-time branches: `HAVE_WAIT4`, `HAVE_WAITPID`, `HAVE_GETRUSAGE`, `HAVE_SPAWNVE/HAVE_SPAWNVPE`, `HAVE_POSIX_SPAWN/HAVE_POSIX_SPAWNP`, `O_CLOEXEC`, `VMS`.
- Dependencies: `pex-common.h`, `libiberty.h`, global `environ`, POSIX fd/process APIs, optional `posix_spawn*`, optional VMS pointer-width helpers, and `xstrerror`.
- Integration role: primary full-featured backend for POSIX-like systems, including real pipes, resource timing, and script-safe exec fallback behavior in the vfork path.
- Risks: descriptor choreography is subtle and platform-branch-specific. The `vfork` path mutates global `environ` in the child and depends on disciplined restoration in the parent. Cleanup with `done` sends `SIGTERM` before waiting, which may surprise callers relying on passive reap semantics during `pex_free`.
- Study notes: the file is effectively three launchers sharing one contract. The `vfork` implementation includes an error-report pipe to preserve child-side `exec` failure details without using unsafe stdio. The no-`waitpid` fallback stores unmatched statuses in a linked list hung off `obj->sysdep`.
