# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_params.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_params.h`
Purpose: central schema for i915 module parameters. Key symbols: GuC bit definitions, `I915_PARAMS_FOR_EACH(param)` master list, `struct i915_params`, global `i915_modparams`, and dump/copy/free prototypes. Integration role: the macro list is the single source of truth reused to define defaults, structure layout, printers, and duplication/free logic. Study note: adding a parameter here has cross-file effects by design; note the comment about keeping bools at the end to avoid holes.
