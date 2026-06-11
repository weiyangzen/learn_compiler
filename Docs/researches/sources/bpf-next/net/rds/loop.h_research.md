# Research: sources/bpf-next/net/rds/loop.h

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/loop.h`
- Purpose: minimal loopback transport declarations.
- Important symbols: `extern struct rds_transport rds_loop_transport`, `rds_loop_net_init`, `rds_loop_net_exit`, `rds_loop_exit`.
- Dependencies/integration/risks: simple interface surface; useful mainly to find module lifecycle entry points.
