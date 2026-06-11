# Research: sources/bpf-next/include/linux/eventpoll.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/eventpoll.h`
Kernel epoll support header. Under `CONFIG_EPOLL` it declares file-release cleanup, `epoll_sendevents()`, `do_epoll_ctl()`, `ep_op_has_event()`, and, with `CONFIG_KCMP`, raw target-file lookup; it also provides the important inline `eventpoll_release()` fast path for `__fput()` cleanup. The bottom half provides `epoll_put_uevent()` with a special ARM OABI override path. Integration is VFS/file teardown, the epoll syscall implementation, and user-copy of ready events. Risk is lifetime/concurrency heavy: the comments on `file->f_ep` explain a nontrivial race argument, and the user-copy helper must preserve layout differences on ARM OABI.
