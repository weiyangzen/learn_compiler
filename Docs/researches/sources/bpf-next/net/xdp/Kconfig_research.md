# Research: sources/bpf-next/net/xdp/Kconfig

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/Kconfig`
- Purpose: Kconfig for AF_XDP sockets and optional diagnostics.
- Important symbols/config: `CONFIG_XDP_SOCKETS` depends on `BPF_SYSCALL`; `CONFIG_XDP_SOCKETS_DIAG` depends on it and builds the `ss`/sock_diag monitoring interface.
- Dependencies/integration: gates the whole `net/xdp` subset here.
- Risks/study notes: no extra protocol dependencies are expressed here beyond BPF syscall support.
