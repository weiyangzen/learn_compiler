# Research: sources/bpf-next/net/sunrpc/Makefile

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/sunrpc/Makefile`
- Purpose: build composition for the SUNRPC subsystem.
- Important symbols/configuration: `sunrpc.o` aggregates the core object list; `auth_gss/` and `xprtrdma/` are separate subdirectories enabled by `CONFIG_SUNRPC_GSS` and `CONFIG_SUNRPC_XPRT_RDMA`. Optional objects are added for debugfs, backchannel, proc stats, and sysctl.
- Integration/risk/study notes: this file shows that SUNRPC is split between a monolithic core object and feature subtrees, so Kconfig choices materially change both feature set and object layout.
