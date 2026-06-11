# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.h`
- Purpose: PCH enum/macros and public API.
- Important symbols: `enum intel_pch`, `INTEL_PCH_TYPE()`, `HAS_PCH_*()` macros, `HAS_PCH_SPLIT()`, detect/init_clock_gating declarations.
- Dependencies/integration: used broadly by PCH display/refclk code to branch on south-display compatibility groups.
- Risks/study notes: enum ordering is semantically important; comment explicitly requires compatibility-based insertion rather than append-only growth.
