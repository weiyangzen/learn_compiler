# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_reg_defs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_reg_defs.h`
Thin passthrough include to i915 register-definition headers. It has no local symbols and exists to satisfy shared code include paths. Risk is entirely ABI drift with upstream i915 header contents.
