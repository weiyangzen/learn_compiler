# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_step.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_step.c`
- Purpose: maps PCI revision IDs or GMD-reported IP steps into normalized `enum intel_step` values for GT/media stepping comparisons.
- Important symbols: per-platform `intel_step_info` tables, `gmd_to_intel_step()`, `intel_step_init()`, and `intel_step_name()`.
- Dependencies/integration: relies on many platform-detection macros from `i915_drv.h` and fills `RUNTIME_INFO(i915)->step`; GMD path bypasses table lookup entirely.
- Risks/study notes: unknown revid handling is heuristic; it scans forward to the next populated entry and may be wrong when stepping order is non-monotonic. Header comment notes `gmd_to_intel_step()` assumes four numeric steps per letter.
