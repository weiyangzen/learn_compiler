# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine.h`
- Purpose: public API and scheduler-property compile-time bounds for hardware engines.
- Important symbols/configuration: `XE_HW_ENGINE_*_{MIN,MAX}` macros derive from Kconfig or defaults; exports init, IRQ, snapshot, lookup, MMIO access, reservation checks, class-to-string, timestamp read, and forcewake-domain helpers.
- Dependencies/integration: used across exec-queue, sysfs, and GT code.
- Study notes: macros define the legal ranges later enforced by sysfs stores.
