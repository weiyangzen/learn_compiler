# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.c`
Purpose: parses and exposes the `i915.mitigations` module parameter controlling security workarounds, currently only residual register clearing. Key symbols: `mitigations` bitmask, `names[]`, `i915_mitigate_clear_residuals()`, parser `mitigations_set()`, formatter `mitigations_get()`, and `module_param_cb_unsafe()`. Dependencies/integration: standalone module-parameter plumbing consumed elsewhere through the boolean query API. Risks/study notes: parser accepts `auto`, `off`, `!name`, and `noname`; unknown tokens hard-fail, and the “auto” state is represented by leaving high bits set in `~0UL`, so formatting logic depends on that encoding.
