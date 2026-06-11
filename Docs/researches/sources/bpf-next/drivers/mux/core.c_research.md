# Research: sources/bpf-next/drivers/mux/core.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/mux/core.c`
- **Purpose:** Core multiplexer subsystem: allocates/registers mux chips, serializes selection, resolves DT-backed consumers, and provides devres-managed helpers.
- **Important symbols/configuration:** `struct mux_state` binds a consumer to a fixed state; `MUX_CACHE_UNKNOWN` aliases `MUX_IDLE_AS_IS`; subsystem device class is `mux`; public APIs include `mux_chip_alloc/register/free`, `mux_control_select*_delay`, `mux_control_deselect`, `mux_control_get`, `devm_mux_state_get_*`.
- **Dependencies:** Device model, `ida` for mux-chip IDs, DT phandle parsing, semaphore-based per-control locking, devres, ktime/fsleep for settle delays.
- **Integration role:** All concrete mux drivers register through this file; all consumers discover controls/states here via OF properties `mux-controls`, `mux-states`, `mux-control-names`, `mux-state-names`, plus `#mux-*-cells`.
- **Risks:** State validity is enforced centrally (`state < mux->states`); driver-side off-by-one state definitions can surface as runtime bugs. Error recovery on failed select re-applies idle state only when idle is not `AS_IS`. `of_find_mux_chip_by_node()` returns a device ref that callers must drop via `mux_control_put()`.
- **Study notes:** The consumer model has two layers: a raw `mux_control` for arbitrary state changes, and `mux_state` for a prebound state parsed from DT. `subsys_initcall` is used so mux core is ready before consumers/controllers in built-in kernels.
