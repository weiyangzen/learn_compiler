# Research: sources/bpf-next/fs/pipe.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/pipe.c`
- Purpose: core pipe/FIFO implementation for anonymous pipes and named FIFOs, covering allocation, read/write paths, polling, `fcntl(F_{GET,SET}PIPE_SZ)`, ioctls, open/release, and pipefs registration.
- Important symbols: `anon_pipe_read()`, `anon_pipe_write()`, `fifo_open()`, `pipe_poll()`, `pipe_fcntl()`, `alloc_pipe_info()`, `pipe_resize_ring()`, `pipe_set_size()`, `create_pipe_files()`, `do_pipe_flags()`. Buffer ops are split between `anon_pipe_buf_ops` and generic helpers like `generic_pipe_buf_try_steal()`.
- Configuration/limits: `PIPE_MIN_DEF_BUFFERS`, runtime sysctls `pipe-max-size`, `pipe-user-pages-hard`, `pipe-user-pages-soft`; optional `CONFIG_WATCH_QUEUE`, `CONFIG_SYSCTL`, `CONFIG_PROVE_LOCKING`. Anonymous notification pipes reject normal writes with `-EXDEV`.
- Dependencies: heavy use of `struct pipe_inode_info`, `struct pipe_buffer`, page allocation/accounting, waitqueues, `fasync`, poll bits, watch queue helpers, and per-user buffer accounting via `user->pipe_bufs`.
- Integration role: this is the VFS-facing backend behind `pipe()`/`pipe2()`, FIFO opens, and the internal pseudo-filesystem `pipefs`; it also exposes exported helpers used by splice/tee-like users of `pipe_buffer`.
- Risks: concurrency is subtle around `head/tail`, mutex vs `rd_wait.lock`, and wakeup ordering; partial writes/reads interact with packet mode and nonblocking semantics; resizing/accounting must stay consistent or user quotas leak; watch-queue pipes add special lock ordering and loss-notification behavior.
- Study notes: focus on ring-buffer invariants (`head/tail` unmasked, power-of-two ring), the merge-small-write optimization in `anon_pipe_write()`, wakeup suppression logic (`wake_writer` / `wake_next_writer` / `wake_next_reader`), and how quota enforcement is applied both on initial allocation and dynamic resize.
