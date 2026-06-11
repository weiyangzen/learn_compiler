# Research: sources/bpf-next/include/linux/mux/driver.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mux/driver.h`
- Purpose: driver-side API and data model for registering mux controller chips.
- Important symbols: `struct mux_control_ops`, `struct mux_control`, `struct mux_chip`, `mux_chip_alloc/register/unregister/free`, devm variants, `mux_chip_priv()`, `mux_control_get_index()`.
- Dependencies/integration: ties into the device model (`struct device` embedded in `mux_chip`) and DT idle-state bindings via `dt-bindings/mux/mux.h`.
- Risks/study notes: comments restrict what mux drivers may mutate before registration (`states`, `idle_state`) and forbid direct writes to `cached_state`; `mux[] __counted_by(controllers)` indicates flexible-array/bounds-awareness is ABI-relevant.
