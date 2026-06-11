# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.h`
- Purpose: exported PCH display/transcoder API, gated on `I915`.
- Important symbols: PCH transcoder presence/query, ILK/LPT enable-disable-get_config functions, M/N getters, sanitize hook.
- Dependencies/integration: consumers can build without full I915 by getting inline no-op stubs.
- Risks/study notes: note the typo in exported name `intel_has_pch_trancoder`; that spelling is part of the interface here.
