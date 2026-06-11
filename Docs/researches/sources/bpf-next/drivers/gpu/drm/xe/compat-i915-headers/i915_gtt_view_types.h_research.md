# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_gtt_view_types.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_gtt_view_types.h`
Compatibility wrapper that includes the upstream i915 GTT view type definitions and then marks `I915_GTT_VIEW_PARTIAL`. The comment says partial view is not supported in xe and should fail build if used. Integration role is compile-time guardrail for shared code; risk is that the macro name alone is a blunt mechanism, so callsites must actually trigger a failure when partial views appear.
