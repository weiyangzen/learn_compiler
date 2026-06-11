# Research: sources/bpf-next/include/linux/errno.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/errno.h`
Kernel-private errno extensions beyond UAPI. It adds restart-path codes (`ERESTARTSYS`, `ERESTARTNOINTR`, `ERESTART_RESTARTBLOCK`), driver/core internal errors like `EPROBE_DEFER`, and protocol-specific values such as NFSv3-related `EBADHANDLE` and `ENOGRACE`. Integration is with syscall restart handling, deferred probing, VFS/ioctl internals, and NFS. The comment explicitly notes user space should not observe `ERESTART*` except via ptrace syscall-exit tracing. Risk is semantic leakage: these codes are internal protocol between subsystems, not general user-visible errors.
