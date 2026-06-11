# Research: sources/bpf-next/include/uapi/linux/un.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/un.h`
Defines the Unix-domain socket address ABI. `UNIX_PATH_MAX`, `struct sockaddr_un`, and Linux-specific `SIOCUNIXFILE` are the exposed pieces, depending on `<linux/socket.h>`. Integration is with AF_UNIX address construction and the socket-file query ioctl. Risk is path truncation/length handling, especially with abstract sockets not described here explicitly.
