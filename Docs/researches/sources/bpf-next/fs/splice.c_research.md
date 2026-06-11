# Research: sources/bpf-next/fs/splice.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/splice.c`
- Purpose: generic kernel splice/vmsplice/tee implementation for pipes, files, and sockets; unrelated to SMB Direct except that SMB Direct code may consume kernel iterator/pipe primitives elsewhere.
- Important symbols/configuration: `splice_to_pipe()`, `copy_splice_read()`, `__splice_from_pipe()`, `iter_file_splice_write()`, `splice_to_socket()`, `do_splice()`, `vmsplice()`, `tee()`, and pipe buffer ops like `page_cache_pipe_buf_ops`, `default_pipe_buf_ops`, `nosteal_pipe_buf_ops`.
- Dependencies: VFS, pipe infrastructure, page cache/folios, sockets, iov_iter, syscalls, fsnotify, security hooks.
- Integration role: provides the generic zero-copy or low-copy data plumbing between kernel objects; within this manifest it mainly matters as a reference for how iterators, pipe buffers, and page ownership rules are handled in core kernel code.
- Risks: lock ordering between two pipes is manually handled to avoid ABBA deadlocks; partial-progress semantics are subtle across blocking/nonblocking, signals, and EOF; pipe-buffer steal/get/release rules are easy to violate in filesystem or socket backends.
- Study notes: useful comparison points for SMB Direct are the iterator handling patterns, page/folio ownership rules, and careful wakeup logic around pipe reader/writer wait queues.
