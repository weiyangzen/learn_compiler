# Research: sources/bpf-next/drivers/thermal/thermal_debugfs.h

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_debugfs.h`
- Purpose: compile-time interface for thermal debugfs hooks.
- Important symbols: declarations for init/add/remove/update/resume hooks; no-op inline stubs when `CONFIG_THERMAL_DEBUGFS` is disabled.
- Dependencies: thermal zone/cooling device forward types and Kconfig.
- Integration role: lets the core call debug instrumentation unconditionally without `#ifdef` noise in call sites.
- Risks: stubbed-out behavior means any logic must not rely on side effects from these helpers.
- Study notes: this is a standard kernel pattern for optional instrumentation surfaces.
