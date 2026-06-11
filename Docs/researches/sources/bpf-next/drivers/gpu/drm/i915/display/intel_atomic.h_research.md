# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_atomic.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_atomic.h`
- Purpose: header for Intel atomic helper entry points and state accessors.
- Important symbols: exported connector property hooks, modeset queries, state duplication/free helpers, atomic state alloc/free/clear, and `intel_atomic_get_crtc_state()`.
- Dependencies/config: forward declarations for DRM and Intel state objects keep callers decoupled from implementation details.
- Integration role: shared contract for any display code that needs Intel-specific atomic state handling.
- Risks: thin wrapper only; misuse risk is mainly semantic, eg. callers assuming returned state already includes all dependent objects.
- Study notes: read alongside `intel_atomic.c`; the header is a compact map of the Intel atomic support surface.
