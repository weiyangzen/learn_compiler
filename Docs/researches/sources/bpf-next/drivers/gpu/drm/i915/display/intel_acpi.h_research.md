# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_acpi.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_acpi.h`
- Purpose: ACPI-facing public API for the display stack.
- Important symbols: registration hooks, DSM query hook, connector ACPI ID/fwnode updates, and ACPI video registration.
- Dependencies/config: guarded by `#ifdef CONFIG_ACPI`; non-ACPI builds receive no-op inline stubs.
- Integration role: lets higher-level display init code call ACPI services without sprinkling config guards throughout the driver.
- Risks: as with other stub headers, silent no-op behavior is intentional but can hide feature absence unless callers are careful.
- Study notes: only exposes lifecycle hooks; implementation detail stays in `intel_acpi.c`.
