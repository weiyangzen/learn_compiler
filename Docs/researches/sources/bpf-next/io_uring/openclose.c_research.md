# Research: sources/bpf-next/io_uring/openclose.c

Source group: `group-003895-fec2b9991660`
Grouped report: `Docs/researches/groups/group-003895-fec2b9991660_research.md`

## `sources/bpf-next/io_uring/openclose.c`
- Purpose: implements `IORING_OP_OPENAT`, `OPENAT2`, `CLOSE`, fixed-fd install, and `PIPE` request prep/issue paths.
- Important symbols: `struct io_open`, `io_openat_force_async()`, `__io_openat_prep()`, `io_openat2()`, `struct io_close`, `io_close()`, `io_install_fixed_fd()`, `struct io_pipe`, `io_pipe_fixed()`, `io_pipe_fd()`.
- Dependencies/integration: uses delayed pathname capture (`delayed_getname*`), VFS open/close helpers (`build_open_flags`, `do_file_open`, `fd_install`, `filp_close`), fixed-file table helpers from `filetable.h`/`rsrc.h`, and ring submit locking around fixed-file mutations.
- Risks/study notes: many ops force async or return `-EAGAIN` on nonblocking submission; open retry logic preserves delayed filename state for cached lookup fallback; close rejects io_uring fds; pipe fixed-slot install has rollback paths that are worth tracing for partial failure behavior.
