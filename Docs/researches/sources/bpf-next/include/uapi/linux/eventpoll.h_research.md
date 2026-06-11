# Research: sources/bpf-next/include/uapi/linux/eventpoll.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/eventpoll.h`
- Purpose: UAPI for `epoll`, including control opcodes, event masks, event struct layout, and busy-poll ioctl parameters.
- Important symbols: `EPOLL_CTL_*`, `EPOLLIN`..`EPOLLET`, special flags like `EPOLLEXCLUSIVE`/`EPOLLWAKEUP`, `struct epoll_event`, `struct epoll_params`, and ioctls `EPIOCSPARAMS`/`EPIOCGPARAMS`.
- Dependencies/integration/risk: includes `<linux/fcntl.h>` and `<linux/types.h>`; `struct epoll_event` is packed on `__x86_64__` to preserve 32-bit compatibility, so layout is ABI-sensitive. Internal-looking `EPOLL_URING_WAKE` is still UAPI-visible.
