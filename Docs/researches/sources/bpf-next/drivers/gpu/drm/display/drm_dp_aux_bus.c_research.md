# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_bus.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_bus.c`
- Purpose: implements the DP AUX bus, allowing endpoint devices (typically eDP panels) to probe as children of a `drm_dp_aux` provider and access the AUX bus directly.
- Important symbols/config: custom `bus_type dp_aux_bus_type`; `of_dp_aux_populate_bus()` finds `aux-bus` DT children, allocates `dp_aux_ep_device_with_data`, marks the node populated, and registers a child device; `dp_aux_ep_probe()` attaches PM domain power, invokes endpoint probe, and optionally runs a `done_probing` callback; devm wrappers and depopulate helpers manage teardown.
- Dependencies/integration/risk/study notes: depends on OF, runtime PM/power domains, `drm_dp_aux`; integration role is infrastructure used by drivers like `ti-sn65dsi86` via `devm_of_dp_aux_populate_ep_devices`; risks are single-child assumptions, OF_POPULATED bookkeeping, and special handling forbidding `done_probing()` from deferring.
