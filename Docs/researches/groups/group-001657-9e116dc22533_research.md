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

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.c`

This file implements the low-level Intel DP AUX transport for i915: register selection by platform, clock-divider/send-control programming, power/VDD handling, packet packing, retries, and the `drm_dp_aux.transfer` callback.

- Purpose and flow:
  `intel_dp_aux_init()` selects platform-specific register accessors and AUX timing callbacks, initializes `drm_dp_aux`, allocates a human-readable AUX name, installs the transfer hook, and enables DPCD probing. `intel_dp_aux_transfer()` converts a DRM AUX message into raw header/data buffers, calls `intel_dp_aux_xfer()`, and maps hardware replies back into DRM AUX semantics.
- Important symbols and configuration:
  Message marshalling uses `intel_dp_aux_header()`, `intel_dp_aux_pack()`, and `intel_dp_aux_unpack()`. Hardware transactions go through `intel_dp_aux_xfer()`, which manages port locking, display power, PPS/VDD, PM QoS latency, busy detection, up to multiple clock-divider variants, and per-attempt retry logic. Platform specialization is split across register selectors (`g4x_*`, `ilk_*`, `skl_*`, `tgl_*`, `xelpdp_*`) and timing helpers (`*_get_aux_clock_divider()`, `*_get_aux_send_ctl()`, `intel_dp_aux_fw_sync_len()`).
- Dependencies and integration role:
  This code bridges DRM’s generic AUX framework to Intel hardware. It depends on display power domains, PPS/VDD control, Type-C/TBT mode state, uncore register access, AUX register macros, and platform feature detection. All higher-level DPCD, EDID, HDCP, and tunnel transactions in `intel_dp.c` ultimately rely on this transport.
- Risks and tricky areas:
  AUX is timing-sensitive and stateful. The implementation guards against disconnected external ports, stale busy bits, receive/timeout errors, and the hardware’s 20-byte message limit. It also has careful locking and power sequencing around eDP VDD and shared PPS state. Regressions here can surface as generic DPCD/EDID flakiness, so the platform-specific divider/send-control selection and the retry/error mapping are high-value review areas.
- Study notes:
  The key path is `intel_dp_aux_transfer()` -> `intel_dp_aux_xfer()`. Read that with the register accessor setup in `intel_dp_aux_init()`. The distinction between DRM AUX request types and raw Intel AUX transactions is cleanly localized here, which makes this file a good boundary for debugging link-management failures below DPCD helper level.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.h`

This header is the small public interface for the Intel AUX transport layer.

- Purpose:
  It declares AUX lifecycle (`intel_dp_aux_init()`, `intel_dp_aux_fini()`), AUX-channel selection (`intel_dp_aux_ch()`), the AUX interrupt wakeup hook (`intel_dp_aux_irq_handler()`), and two utility helpers (`intel_dp_aux_pack()`, `intel_dp_aux_fw_sync_len()`).
- Integration role:
  It is the contract consumed by DP initialization and IRQ code in the broader DP stack. The interface is intentionally narrow: register-level details stay private to `intel_dp_aux.c`, while callers only see setup/teardown, channel discovery, and a couple of reusable helpers.
- Risks and notes:
  The header assumes callers already manage the broader DP object lifecycle and platform state. Since it exposes only a thin API, most correctness constraints live in the `.c` implementation rather than here.
