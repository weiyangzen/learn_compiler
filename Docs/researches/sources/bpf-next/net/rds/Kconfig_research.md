# Research: sources/bpf-next/net/rds/Kconfig

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/Kconfig`
- Purpose: build-time switches for RDS core, TCP transport, Infiniband/RDMA transport, debugging, and GCOV profiling.
- Important symbols/configuration: `CONFIG_RDS` is the base protocol; `CONFIG_RDS_RDMA` adds Infiniband transport with RDMA operations; `CONFIG_RDS_TCP` adds TCP transport; `CONFIG_RDS_DEBUG` toggles compile-time debug logging; `CONFIG_GCOV_PROFILE_RDS` enables coverage instrumentation.
- Dependencies: core needs `INET`; RDMA transport needs Infiniband plus address translation; TCP transport is effectively always buildable once `RDS` is enabled.
- Integration role: determines which transport backends and diagnostics become part of the RDS subsystem.
- Risks and study notes: transport selection matters semantically because only RDMA transport supports memory-region operations.
