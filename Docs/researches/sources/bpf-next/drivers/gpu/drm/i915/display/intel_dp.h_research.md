# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp.h

Source group: `group-001657-9e116dc22533`
Grouped report: `Docs/researches/groups/group-001657-9e116dc22533_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp.h`

This header exposes the DP/eDP public API used across the i915 display code and defines the shared limit structure for link-computation policy.

- Purpose:
  It declares connector init/detect/configuration helpers, link-bandwidth math, DSC/FEC capability and configuration APIs, AUX-facing helpers, SDP/infoframe support, MST suspend/resume hooks, and a joiner-candidate iteration macro.
- Important symbols:
  `struct link_config_limits` is central: it separates rate/lane constraints from uncompressed pipe-bpp limits and compressed/uncompressed link-bpp_x16 limits. Key APIs include `intel_dp_compute_config()`, `intel_dp_compute_config_limits()`, `intel_dp_dsc_compute_config()`, `intel_dp_link_required()`, `intel_dp_max_link_data_rate()`, `intel_dp_compute_min_hblank()`, and `intel_dp_joiner_candidate_valid()`. `for_each_joiner_candidate(...)` encodes the joiner search pattern used by the implementation.
- Dependencies and integration role:
  The header sits between `intel_dp.c`, AUX code, encoder code, and other display subsystems. It depends on DRM connector/encoder/crtc state types and i915 display abstractions, but intentionally keeps only forward declarations plus a small local struct.
- Risks and notes:
  The API surface is broad and mixes policy helpers, lifecycle hooks, and math utilities, so call sites need to understand preconditions such as cached DPCD/EDID validity and whether fields in `intel_crtc_state` are prefilled. There is also a duplicated declaration of `intel_dp_supports_fec()`, which is harmless but signals header hygiene drift in a large interface.
