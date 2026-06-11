# Research: sources/bpf-next/include/linux/socket.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/socket.h`
Core in-kernel socket API header defining generic address/message/control-message types and the syscall/helper prototypes layered around them. Important structures are `sockaddr_unsized` for callbacks with variable-length addresses, `msghdr`/`user_msghdr`/`mmsghdr` for sendmsg/recvmsg paths, and `cmsghdr` plus `CMSG_*` macros for ancillary data walking. It also centralizes AF/PF family numbers, `MSG_*` flags, `SOL_*` levels, and prototypes for `__sys_socket*`, `__sys_sendmsg*`, `__sys_recvmsg*`, bind/connect/listen/accept helpers. Risks/study notes: ancillary parsing is subtle, and the comments around `__cmsg_nxthdr()` are explicit that callers must still validate `cmsg_len` against `msg_controllen` before touching payload data.
