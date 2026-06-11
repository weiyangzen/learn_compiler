# Research: sources/bpf-next/net/socket.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/socket.c`
- Purpose: core BSD-socket file/syscall layer. This file owns `sockfs`, the socket file operations, top-level syscall implementations, protocol-family registration, and shared helpers for send/recv/ioctl/setsockopt/getsockopt.
- Important symbols/dependencies: `socket_file_ops`, `sock_alloc()/sock_alloc_file()`, `sock_sendmsg()/sock_recvmsg()`, `__sys_socket*`, `__sys_sendmsg/__sys_recvmsg`, `do_sock_setsockopt()/do_sock_getsockopt()`, and `sock_register()/sock_unregister()`. It depends on protocol `proto_ops`, LSM hooks, cgroup/BPF sockopt hooks, compat shims, splice hooks, and sockfs inode/xattr plumbing.
- Integration/risk/study notes: this is the generic entry layer every address family plugs into, so refcounting and module-owner transitions are critical. Usercopy/compat paths are broad and subtle; notable fast paths include LSM bypass reuse for repeated `sendmmsg()` destinations and direct fallback to protocol-specific `splice_read`, `ioctl`, and sockopt handlers.
