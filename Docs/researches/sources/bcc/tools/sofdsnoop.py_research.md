# Research: sources/bcc/tools/sofdsnoop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/sofdsnoop.py`
- Purpose: traces file descriptors transferred over Unix sockets using `SCM_RIGHTS`, for both send and receive paths.
- Important symbols: `val_t` includes `action`, socket fd, count, up to `MAX_FD=10` descriptors, timestamp, and comm; BPF maps `detach_ptr` and `sock_fd` correlate recv/sendmsg state; macro-unrolled `SEND_260` chunks emit multiple events for large descriptor sets.
- Dependencies/config: hooks syscall `sendmsg`/`recvmsg` plus kernel helpers `__scm_send` and `scm_detach_fds`; userland resolves fd targets through `/proc/<tid>/fd/<fd>`.
- Integration role: mixes syscall-level socket-fd capture with ancillary-data parsing inside kernel helpers to show the actual descriptors moved.
- Risks/study notes: only first 10 fds per emitted event and unrolled batches cap practical coverage; `/proc` path resolution is race-prone and uses TID-scoped lookups that may return `N/A`; filtering is compiled into BPF and name filtering is post-event.
