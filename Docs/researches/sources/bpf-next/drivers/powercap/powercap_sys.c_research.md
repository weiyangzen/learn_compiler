# Research: sources/bpf-next/drivers/powercap/powercap_sys.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/powercap/powercap_sys.c`
Purpose: generic `powercap` sysfs/class layer that registers control types and zones, synthesizes constraint attributes, and routes sysfs reads/writes into driver callbacks. Important symbols: `powercap_register_control_type()`, `powercap_register_zone()`, `powercap_unregister_*()`, seeded `constraint_attrs[]`, `create_power_zone_common_attributes()`, and the `powercap_class`.

Dependencies/integration: consumers provide `struct powercap_control_type_ops`, `powercap_zone_ops`, and `powercap_zone_constraint_ops`; this layer manages IDs with `idr`, allocates device attribute arrays dynamically, and exposes standard attributes like `enabled`, `energy_uj`, `constraint_N_power_limit_uw`. Risks/study notes: attribute generation is global and pre-seeded once at init; zone registration requires either energy or power getters plus valid control type membership; lifetime is subtle because `device_unregister()` drives final cleanup and may call driver `release` hooks that free enclosing objects.
