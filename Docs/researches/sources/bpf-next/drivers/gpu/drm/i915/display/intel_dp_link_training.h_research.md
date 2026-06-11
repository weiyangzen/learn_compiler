# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_link_training.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_link_training.h`
- Purpose: exported declarations for DP link training, LTTPR handling, UHBR SDP CRC setup, and debugfs registration.
- Important symbols/config:
  - Public APIs mirror major training phases and helpers.
  - Inline helper `intel_dp_training_pattern_symbol()` strips `DP_LINK_SCRAMBLING_DISABLE` from a programmed pattern.
- Dependencies:
  - Includes `drm_dp_helper.h` for DP constants/types.
- Integration role:
  - Shared contract between training code and other DP/MST/test/tunnel code.
- Risks:
  - None directly; the header mostly exposes mutable operational APIs.
- Study notes:
  - Helpful for locating the training-related surface area without reading the whole `.c` file first.
