# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_edram.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_edram.c`
Purpose and integration: detects platform eDRAM presence/size during early hardware probe. The result feeds capability macros like `HAS_EDRAM()`/`HAS_WT()` used elsewhere.

Important symbols/config: `i915_edram_detect()` gates on Haswell/Broadwell/gen9+, reads `HSW_EDRAM_CAP`, checks `EDRAM_ENABLED`, and sets `i915->edram_size_mb`; pre-gen9 returns a fixed 128MB, while gen9+ derives size via `gen9_edram_size_mb()` from capability bitfields.

Risks and study notes: this is intentionally read-only because GT funcs are not yet fully set up. Size derivation is platform-generation dependent and intentionally coarse on older hardware. Logging is via `drm_info()` once detected.
