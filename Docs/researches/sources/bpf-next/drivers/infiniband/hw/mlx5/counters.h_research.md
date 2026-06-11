# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/counters.h

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/counters.h`
Purpose: declarations for the mlx5 counters subsystem.

- Important symbols: `mlx5_ib_counters_init()`, `mlx5_ib_counters_cleanup()`, `mlx5_ib_counters_clear_description()`, `mlx5_ib_flow_counters_set_data()`, `mlx5_ib_get_counters_id()`, `mlx5r_is_opfc_shared_and_in_use()`.
- Dependencies: includes `mlx5_ib.h`.
- Integration role: exposes the counters API to the rest of the mlx5 IB driver, especially QP/flow-steering code that needs counter IDs or shared-op-counter checks.
- Risks: small surface, but it encodes cross-module contracts for counter ownership and shared flow-counter reuse.
- Study notes: pair this header with `counters.c`; the exported functions reflect the subsystem’s main external touchpoints: init/cleanup, flow-counter description management, and QP-facing counter lookup/binding support.
