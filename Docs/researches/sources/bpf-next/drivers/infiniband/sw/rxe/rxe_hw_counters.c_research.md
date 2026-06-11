# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_hw_counters.c`
- Purpose: exposes RXE software counters through RDMA HW stats APIs.
- Important symbols: `rxe_counter_descs[]`, `rxe_ib_get_hw_stats()`, `rxe_ib_alloc_hw_port_stats()`.
- Dependencies: counter enum from `rxe_hw_counters.h`, atomic64 device counters, RDMA stats allocation helpers.
- Integration role: user-visible operational telemetry for retries, packet counts, RNR, sequence errors, etc.
- Risks: stats are simple snapshots; port argument is validated but counters are device-global in this code.
- Study notes: use the descriptor names to interpret counter increments in completer/receiver/requester paths.
