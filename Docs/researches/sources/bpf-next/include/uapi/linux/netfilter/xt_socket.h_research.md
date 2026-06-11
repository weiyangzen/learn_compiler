# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_socket.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_socket.h`
Purpose: socket match ABI. Important symbols: `XT_SOCKET_*` flags and three revision structs with one-byte `flags`. Integration role: matches packets that can be associated with sockets, optionally restoring socket mark; risks/study notes: supported flag set expands by revision (`TRANSPARENT`, `NOWILDCARD`, `RESTORESKMARK`).
