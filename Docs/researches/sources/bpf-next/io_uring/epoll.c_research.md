# Research: sources/bpf-next/io_uring/epoll.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/epoll.c`
- Purpose: io_uring wrappers for `epoll_ctl` and event delivery from an epoll file.
- Important symbols: `io_epoll_ctl_prep()/io_epoll_ctl()` and `io_epoll_wait_prep()/io_epoll_wait()`.
- Dependencies/integration: uses `do_epoll_ctl()` and `epoll_sendevents()`, with nonblocking retry behavior mapped to `-EAGAIN`.
- Risks/study notes: `epoll_wait` here is not a sleeping wait syscall equivalent; it just drains ready events from `req->file` and asks the core to retry later when zero were available.
