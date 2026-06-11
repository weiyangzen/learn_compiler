# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_tunnel.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_tunnel.h`
- Purpose: feature-gated public interface for DP tunnel support, with real declarations when tunnel config is enabled and no-op/`-EOPNOTSUPP` stubs otherwise.
- Important symbols/config:
  - Compile-time gate:
    - `(CONFIG_DRM_I915_DP_TUNNEL && I915)` or
    - `(CONFIG_DRM_XE_DP_TUNNEL && !I915)`.
  - Full API surface for detect/lifecycle, atomic bandwidth state, and manager init/cleanup.
- Dependencies:
  - `errno.h`, `types.h`, forward declarations.
- Integration role:
  - Lets the rest of i915 call tunnel hooks unconditionally while compiling out the feature cleanly when disabled.
- Risks:
  - Stubbed `intel_dp_tunnel_atomic_alloc_bw()` returns `0` despite being declared as `int`; callers must tolerate stub semantics.
  - Behavior differs substantially by config, so debugging needs awareness of whether tunnel support was compiled in.
- Study notes:
  - This header documents the optional-feature boundary clearly; it is the quickest way to identify all tunnel touchpoints in the driver.
