# Research: sources/bpf-next/fs/ocfs2/cluster/tcp_internal.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/tcp_internal.h`
Private protocol/state definitions for the transport layer. It defines wire magic values, `O2NET_PROTOCOL_VERSION`, handshake layout, node/socket-container structs, handler/status-wait structs, debug tracking, and internal quorum-delay math (`O2NET_QUORUM_DELAY_MS`). This file is the ABI contract between transport code paths in `tcp.c` and higher users like DLM over message types and completion semantics. Study `o2net_sock_container` ownership/work/timer fields and `o2net_node`’s delayed-work/error model closely; protocol-version bumps here are cluster-compatibility critical.
