# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.h

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.h`
- Purpose: small public header for the generic legacy DPM helpers used by ASIC-specific backends.
- Important symbols/configuration: exposes debug print helpers, BIOS parsing/cleanup entry points, thermal controller setup, VCE-state lookup, clock recomputation, and the thermal work handler.
- Dependencies: assumes AMDGPU core types and workqueue types are already visible to includers.
- Integration role: `kv_dpm.c` includes this to reuse generic PowerPlay parsing and clock recomputation logic instead of duplicating it.
- Risks: minimal by itself; the main concern is that it exposes cross-file contracts without documenting ownership or sequencing.
- Study notes: useful as an index of generic services a legacy DPM backend is expected to call.
