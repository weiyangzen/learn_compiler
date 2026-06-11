# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp.c

Source group: `group-001657-9e116dc22533`
Grouped report: `Docs/researches/groups/group-001657-9e116dc22533_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp.c`

This is the main i915 DisplayPort/eDP policy and state machine file. It spans capability discovery, mode validation, link-rate/lane selection, DSC/FEC/joiner handling, AUX-visible sink configuration, hotplug/MST servicing, protocol-converter support, infoframe/SDP programming, and connector lifecycle.

- Purpose and flow:
  `intel_dp_init_connector()` sets up connector type, AUX, default sink caps, source/common rates, MST, HDCP, and PSR. Runtime detect paths (`intel_dp_detect()`, `intel_dp_detect_dpcd()`, `intel_edp_init_dpcd()`) populate DPCD/EDID-derived state. Modeset computation centers on `intel_dp_compute_config()`, which derives output format, link config, DSC/FEC state, M/N, SDPs, DRRS/PSR/VRR, and tunnel bandwidth usage.
- Important symbols and configuration:
  Link capability helpers include `intel_dp_set_source_rates()`, `intel_dp_set_sink_rates()`, `intel_dp_set_common_rates()`, `intel_dp_max_link_rate()`, `intel_dp_max_lane_count()`, and link-config sorting via `intel_dp_link_config_init()`. Bandwidth math is concentrated in `intel_dp_link_bw_overhead()`, `intel_dp_link_required()`, `intel_dp_effective_data_rate()`, and `intel_dp_max_link_data_rate()`. DSC policy is extensive: `intel_dp_has_dsc()`, `intel_dp_dsc_get_slice_config()`, `intel_dp_dsc_compute_params()`, `intel_dp_dsc_compute_config()`, `intel_dp_mode_valid_with_dsc()`, plus compressed-bpp alignment helpers. Joiner/MSO handling uses `intel_dp_has_joiner()`, `intel_dp_joiner_needs_dsc()`, `intel_dp_compute_link_for_joined_pipes()`, and `intel_edp_mso_init()/intel_edp_mso_mode_fixup()`.
- Dependencies and external contracts:
  The file relies heavily on DRM DP/DSC helpers (`drm_dp_*`, `drm_dsc_*`, `drm_hdmi_*`), i915 display state types (`intel_crtc_state`, `intel_connector`, `intel_digital_port`), panel/PPS/PSR/ALPM/VRR subsystems, MST topology management, HDCP, tunnel bandwidth management, and platform feature macros (`DISPLAY_VER`, `HAS_DSC`, `HAS_UNCOMPRESSED_JOINER`, etc.). Much of the policy is driven by cached DPCD/EDID/VBT fields stored in `intel_dp` and `intel_connector`.
- Integration role:
  This file is the DP-specific glue between sink discovery and atomic modesetting. It translates sink/source capabilities into concrete `intel_crtc_state` programming fields, coordinates downstream devices like PCON/LSPCON/branch DSC decompression, and feeds later hardware programming paths with validated link, compression, colorimetry, infoframe, and retry/retrain state.
- Risks and tricky areas:
  The code is highly stateful and platform-conditional. Cached link params can diverge from hardware, explicitly noted in `intel_dp_link_params_valid()`. There are many fallback/quirk paths for bad DPCD, HBR3 instability, DSC throughput bugs, FRL/PCON behavior, and eDP BIOS misinformation. DSC and joiner decisions are interdependent and easy to regress because pipe count, slice count, compressed bpp, dotclock, and FEC/UHBR semantics interact. MST/shared DSC decompression AUX reference counting is subtle. HPD short-pulse handling mixes IRQ acknowledgment, retrain scheduling, tunnel/MST events, and sink-count semantics.
- Study notes:
  Read this as layered policy: first capability discovery, then rate/lane intersection, then mode validation, then config computation, then runtime maintenance (HPD/retrain/MST). The core decision points are `intel_dp_mode_valid()`, `intel_dp_compute_config_limits()`, `intel_dp_compute_link_config()`, and `intel_dp_dsc_compute_config()`. For debugging, the most informative state caches are source/sink/common rates, `link.*`, `dfp.*`, DSC caps, and joiner/MSO flags.
