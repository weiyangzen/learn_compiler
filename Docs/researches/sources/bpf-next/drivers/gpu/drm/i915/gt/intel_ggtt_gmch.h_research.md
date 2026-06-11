# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.h`
- Purpose: declaration layer for the GMCH GGTT backend, with x86-only real APIs and non-x86 stubs.
- Important symbols/configuration: `intel_ggtt_gmch_flush()`, `intel_ggtt_gmch_enable_hw()`, `intel_ggtt_gmch_probe()`, and stubbed `-ENODEV` inline fallbacks under `!CONFIG_X86`.
- Dependencies: `intel_gtt.h` for core GGTT types and error codes.
- Integration role: lets common GGTT code compile across architectures while only exposing the legacy GMCH implementation on x86.
- Risks: callers must handle `-ENODEV` on non-x86 builds.
- Study notes: this is a platform-guard header, not a policy layer.
