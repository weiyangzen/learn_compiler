# Research: sources/bpf-next/drivers/infiniband/core/restrack.h

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/restrack.h`
Purpose: lightweight internal header defining the per-device restrack root structure and public internal function prototypes.

- Important symbols: `struct rdma_restrack_root` with `struct xarray xa` and cyclic `next_id`; prototypes for init/clean/add/del/new/set-name/parent-name helpers.
- Dependencies: relies on `struct rdma_restrack_entry` and `enum rdma_restrack_type` from external RDMA headers, not defined here.
- Integration role: consumed by core/device code to allocate tracking roots and register entries.
- Risks: minimal; the interesting semantics live in `restrack.c`.
- Study notes: useful mainly as a map for what restrack exports internally.
