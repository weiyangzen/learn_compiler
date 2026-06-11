# Research: sources/bpf-next/net/rds/Makefile

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/rds/Makefile`
- Purpose: object composition for RDS core and transport modules.
- Important symbols/configuration: `rds-y` lists core protocol pieces, `rds_rdma-y` builds the Infiniband implementation, `rds_tcp-y` builds the TCP transport, and `ccflags-$(CONFIG_RDS_DEBUG)` injects `-DRDS_DEBUG`.
- Dependencies: mirrors Kconfig symbols and enables GCOV via `GCOV_PROFILE := y`.
- Integration role: shows the architectural split between socket/core logic and per-transport code.
- Risks and study notes: debug behavior is compile-time, not runtime; RDMA pieces are spread across many files, so API stability depends heavily on shared headers like `rds.h`, `ib.h`, and `ib_mr.h`.
