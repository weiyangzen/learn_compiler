# Research: sources/bpf-next/include/linux/platform_data/mlxreg.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mlxreg.h`
Purpose: large shared platform-data API for Mellanox register-driven hotplug, watchdog, and misc CPLD features. Key symbols: watchdog/hotplug enums, notifier/device/core/item/platform structs, extensive register/mask metadata, and completion callbacks. Integration role is a schema for declarative platform descriptions consumed by mlxreg drivers. Risks/study: many structs mix static topology with dynamic handles; several fields are overloaded by feature type, so tracing real driver consumers is essential.
