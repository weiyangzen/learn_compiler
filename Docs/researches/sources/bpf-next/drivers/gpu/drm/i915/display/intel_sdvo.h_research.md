# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.h

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo.h`
- Purpose: public declaration surface for SDVO support inside i915 display code.
- Important symbols/configuration:
  - `intel_sdvo_port_enabled()`: register-level enabled-state query.
  - `intel_sdvo_init()`: port/encoder initialization entry point.
  - `#ifdef I915` stub behavior: when not building full i915 support, both APIs become inline no-op `false` returns.
- Dependencies: `linux/types.h`, `i915_reg_defs.h`, forward declarations for `intel_display`, `pipe`, and `port`.
- Integration role: isolates callers from SDVO implementation details and lets common display code compile with or without full SDVO support.
- Risks:
  - Stubbed `false` behavior can silently disable SDVO features in non-`I915` builds if callers do not distinguish “unsupported” from “not present.”
- Study notes:
  - This is intentionally tiny; the real ABI surface is only two functions.
