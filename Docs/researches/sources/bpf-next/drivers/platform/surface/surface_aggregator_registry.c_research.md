# Research: sources/bpf-next/drivers/platform/surface/surface_aggregator_registry.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_aggregator_registry.c`
Defines the static software-node registry that materializes non-enumerable SSAM client devices for specific Surface models, using ACPI IDs or DT compatibles to choose one of several node groups. Important content is the software-node naming convention (`ssam:dd:cc:tt:ii:ff`), per-model node groups (`sp8`, `sp9`, `sl5`, `sls1`, etc.), and `ssam_platform_hub_probe()` which binds the controller, registers the node group, sets a secondary fwnode, and calls `__ssam_register_clients()`. Integration role is pure device instantiation metadata; risk is maintenance fragility because model coverage, properties such as `"has_fan"`, and device topology are all table-driven.
