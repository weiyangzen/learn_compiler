# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_step.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_step.h`
- Purpose: small interface for step decoding and naming.
- Important symbols: `struct intel_step_info` with `graphics_step` and `media_step`, plus `intel_step_init()` and `intel_step_name()`.
- Dependencies/integration: pulls external step definitions from `<drm/intel/step.h>` and is consumed by runtime info initialization.
- Risks/study notes: the comment on four steps per letter is an ABI-like assumption for `gmd_to_intel_step()`; changes in enum layout would affect correctness.
