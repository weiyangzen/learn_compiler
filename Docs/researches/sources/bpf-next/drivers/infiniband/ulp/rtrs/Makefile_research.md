# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/Makefile

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/Makefile`
- Purpose: build rules for RTRS core/client/server objects and trace compilation flags.
- Important symbols/configuration: `rtrs-client-y`, `rtrs-server-y`, `rtrs-core-y`; both `rtrs-clt-trace.o` and `rtrs-srv-trace.o` add `-I$(src)` for local trace header inclusion; objects are tied to `CONFIG_INFINIBAND_RTRS*`.
- Integration role and notes: tracepoint objects are built as part of client/server aggregates, while shared logic lives in `rtrs-core.o`. The explicit local include path is needed for generated trace include mechanics.
