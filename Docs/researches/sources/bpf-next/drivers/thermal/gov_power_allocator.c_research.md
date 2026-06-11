# Research: sources/bpf-next/drivers/thermal/gov_power_allocator.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/gov_power_allocator.c`
- Purpose: IPA-style governor that converts thermal error into a total power budget with a PID controller, then splits that budget across power actors.
- Key symbols: `struct power_allocator_params` stores PID state and actor buffers; `pid_controller()` uses `k_po/k_pu/k_i/k_d`, sustainable power, and passive delay; `allocate_power()` gathers `get_requested_power/state2power`, runs PID, `divvy_up_power()`, and applies `power2state`.
- Dependencies/integration: requires cooling devices implementing the power actor API; relies on EM-backed `state2power/power2state/get_requested_power`; manages per-zone setup in `power_allocator_bind()/unbind()/update_tz()`.
- Risks/study notes: `trip_max` is derived from last passive trip or last active trip, so trip ordering matters; PID constants may be estimated if firmware data is absent; actor buffer sizing is updated on bind/unbind/weight change; below switch-on trip it explicitly restores maximum power and resets controller state.
