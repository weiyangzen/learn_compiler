# Research: sources/bpf-next/drivers/power/supply/wilco-charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/wilco-charger.c`
- Purpose/integration: small Wilco EC charge-control shim exposing charge mode plus start/end thresholds through the power-supply class and EC property IDs `0x0710`..`0x0712`.
- Key points/risks: conversion helpers map between EC-specific `enum charge_mode` and `POWER_SUPPLY_PROP_CHARGE_TYPE`; setters validate threshold ranges (`50..95`, `55..100`) before calling Wilco EC byte-property accessors. `property_is_writeable()` returns true for all properties unconditionally, relying on the set callback to reject unsupported IDs.
