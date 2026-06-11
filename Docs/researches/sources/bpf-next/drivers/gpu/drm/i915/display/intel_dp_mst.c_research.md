# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_mst.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_mst.c`
- Purpose: implements DP MST source support in i915, including fake stream encoders, dynamic MST connectors, payload allocation, per-stream modeset sequencing, DSC/FEC-aware bandwidth computation, and topology-aware atomic checks.
- Important symbols/config:
  - Encoder lifecycle: `mst_stream_encoder_create()`, `intel_dp_mst_encoder_init()`, cleanup helpers.
  - Stream config/BW logic: `intel_dp_mtp_tu_compute_config()`, `mst_stream_compute_config()`, DSC fallback and hblank-expansion quirk handling.
  - Atomic topology/BW checks: `intel_dp_mst_atomic_check_link()`, `mst_connector_atomic_check()`, `intel_dp_mst_crtc_needs_modeset()`.
  - Runtime enable/disable sequencing: `mst_stream_pre_enable`, `mst_stream_enable`, `mst_stream_disable`, `mst_stream_post_disable`.
  - Topology manager callbacks: `mst_topology_add_connector()`, `mst_topology_poll_hpd_irq()`.
- Dependencies:
  - Deeply tied to DRM MST core, Intel atomic state, DDI/transcoder programming, DSC/FEC/VRR/audio/PSR helpers, HDCP init, tunnel logic, and link-bandwidth reduction code.
- Integration role:
  - Bridges DRM’s MST topology manager with i915’s per-pipe encoder model.
  - Tracks active MST streams and coordinates shared-link state across multiple transcoders on one DP port.
  - Handles per-stream connector hotplug/detect/mode validation and payload programming.
- Risks:
  - Very stateful: active stream count, primary/master transcoder rules, payload part1/part2 ordering, and ACT wait handling must remain consistent.
  - Bandwidth calculation mixes local TU programming, remote PBN/slot allocation, DSC, FEC, SSC, and platform quirks; regressions here can show up as “mode rejected” or intermittent link failures.
  - Topology-wide forced modesets are triggered by some DSC decompression changes; subtle atomic interactions are expected.
- Study notes:
  - Read in layers: fake encoder model, then config/BW calculation, then atomic checks, then enable/disable sequencing.
  - The comments at the top accurately frame the hardware/software model and are worth treating as part of the design spec.
