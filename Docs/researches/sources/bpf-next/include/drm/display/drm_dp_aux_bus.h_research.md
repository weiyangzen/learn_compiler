# Research: sources/bpf-next/include/drm/display/drm_dp_aux_bus.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp_aux_bus.h`
- Purpose: defines a Linux bus model for devices discovered behind a DP AUX channel, mainly eDP/DP AUX endpoints like panels.
- Important symbols: `dp_aux_ep_device` wraps `struct device` plus backpointer to `drm_dp_aux`; `dp_aux_ep_driver` defines probe/remove/shutdown callbacks. Population helpers (`of_dp_aux_populate_bus`, `devm_*`, depopulate) create child devices from DT. Deprecated compatibility wrappers preserve older semantics.
- Dependencies/integration: depends on Linux device model, module tables, OF population, and `drm_dp_aux`. Driver registration uses `__dp_aux_dp_driver_register()`.
- Risks: old API wrappers normalize `-ENODEV` to success, which can mask the distinction between “no children” and “bus setup succeeded.” Endpoint drivers must use the specialized conversion helpers, not raw container assumptions.
- Study notes: this is infrastructure, not transport logic; the key concept is representing AUX-side children as a proper bus rather than ad hoc panel lookup.
