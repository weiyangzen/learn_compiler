## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.c`
- Purpose: implements eDP backlight control over DP AUX for i915, supporting both Intel’s proprietary HDR/TCON path and the VESA eDP backlight interface, with runtime probing and fallback.
- Important symbols/config:
  - Intel proprietary DPCD addresses/macros like `INTEL_EDP_HDR_TCON_CAP*`, `INTEL_EDP_HDR_GETSET_CTRL_PARAMS`, `INTEL_EDP_BRIGHTNESS_NITS_*`.
  - `enum intel_dp_aux_backlight_modparam` gates probing via `display->params.enable_dpcd_backlight`.
  - Two callback tables: `intel_dp_hdr_bl_funcs` and `intel_dp_vesa_bl_funcs`.
  - Entry point: `intel_dp_aux_init_backlight_funcs()`.
- Dependencies:
  - DP AUX helpers: `drm_dp_dpcd_read*`, `drm_edp_backlight_*`.
  - i915 panel/backlight helpers: PWM setup/get/set/enable/disable, HDR mode detection, colorimetry helpers, EDID/HDR metadata stored in `connector->base.display_info`.
- Integration role:
  - Chooses one backlight backend and installs `panel->backlight.funcs`.
  - Mixes AUX and PWM depending on panel capability and current HDR/SDR mode.
  - Writes panel luminance override and content luminance metadata into DPCD when Intel HDR path is active.
- Risks:
  - Probe order matters: Intel path is intentionally tried before VESA because Intel OUI programming can break later VESA probing.
  - Proprietary Intel path is rejected unless HDR static metadata exists, except when forced by module param; this avoids ambiguous nits scaling but can leave otherwise-working hardware unused.
  - Several “assume full brightness” / fallback paths can mask partial sink misconfiguration.
- Study notes:
  - Good file for understanding how i915 bridges panel VBT hints, EDID metadata, DPCD capability bits, and legacy PWM into one backlight abstraction.
  - Compare `*_setup_backlight`, `*_enable_backlight`, and `*_set_backlight` pairs to see SDR/HDR mode switching semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.h`
- Purpose: public declaration for AUX backlight initialization.
- Important symbols/config:
  - `int intel_dp_aux_init_backlight_funcs(struct intel_connector *intel_connector);`
- Dependencies:
  - Only forward-declares `struct intel_connector`.
- Integration role:
  - Minimal interface used by DP/eDP bring-up code to install AUX backlight callbacks.
- Risks:
  - None visible here; purely a narrow API surface.
- Study notes:
  - The real behavior is entirely in the `.c` file; this header exists to keep DP display code loosely coupled.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_regs.h`
- Purpose: register definition header for Intel DP AUX channel MMIO registers and bitfields across platform generations.
- Important symbols/config:
  - Address macros for AUX control/data registers: `DP_AUX_CH_CTL()`, `DP_AUX_CH_DATA()`, `PCH_DP_AUX_CH_*`, `XELPDP_DP_AUX_CH_*`.
  - Generation-specific channel remapping via `__xe2lpd_aux_ch_idx()`.
  - Control/status bits such as `DP_AUX_CH_CTL_SEND_BUSY`, `DONE`, `TIME_OUT_ERROR`, message-size fields, precharge/sync pulse fields.
  - `XE2LPD_PICA_PW_CTL` power-well control definitions.
- Dependencies:
  - Uses MMIO helper macros from `intel_display_reg_defs.h`.
  - Expects AUX channel enums/macros like `AUX_CH_A`, `AUX_CH_USBC1`.
- Integration role:
  - Provides the low-level ABI between i915 display code and AUX hardware blocks.
  - Shared register vocabulary for AUX transfer engine programming.
- Risks:
  - Heavy platform-conditional address mapping; wrong channel index logic would silently hit wrong MMIO addresses.
  - Some fields are generation-overloaded (`BIT(14/13/12/11)` meanings differ), so callers must be display-version aware.
- Study notes:
  - Useful as a hardware map, not as behavior. Pair with the AUX transfer implementation to see how these fields are actually programmed.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.c`
- Purpose: implements DisplayPort HDCP 1.4 and HDCP 2.2 transport/shim logic for both SST and MST connectors.
- Important symbols/config:
  - HDCP 1.x AUX helpers: `intel_dp_hdcp_write_an_aksv`, `read_bksv`, `read_bstatus`, `read_ri_prime`, `read_ksv_fifo`, `read_v_prime_part`.
  - HDCP 2.2 message table `hdcp2_dp_msg_data[]` maps message IDs to DPCD offsets and timing behavior.
  - Shim tables: `intel_dp_hdcp_shim` and `intel_dp_mst_hdcp_shim`.
  - Entry point: `intel_dp_hdcp_init()`.
- Dependencies:
  - DRM DP/HDCP helpers, MST helpers, wait queues/atomics in `struct intel_hdcp`, DDI register programming helpers, HDCP register macros.
  - AUX/DPCD transport is the only visible wire protocol here.
- Integration role:
  - Adapts generic Intel HDCP state machine code to DP-specific read/write semantics.
  - For MST, adds stream encryption/select handling and remote capability queries through per-port AUX.
  - Skips eDP in `intel_dp_hdcp_init()`.
- Risks:
  - Timing-sensitive code mixes CP_IRQ waits, fixed delays, and per-message read deadlines; marginal sinks can fail intermittently.
  - HDCP 2.2 receive path truncates/reshapes message sizes dynamically for receiver ID lists, so offset/length mistakes would corrupt authentication.
  - `intel_dp_hdcp_toggle_signalling()` is a no-op for SST DP; callers must rely on other hooks for actual stream encryption state.
- Study notes:
  - The shim tables are the quickest way to understand what the common HDCP core expects from transport backends.
  - The `*_get_capability()` split between local SST and remote MST port AUX is important.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.h`
- Purpose: declaration header for DP HDCP initialization.
- Important symbols/config:
  - `int intel_dp_hdcp_init(struct intel_digital_port *dig_port, struct intel_connector *intel_connector);`
- Dependencies:
  - Forward declarations only.
- Integration role:
  - Lets connector/DP setup code hook HDCP shims onto a connector.
- Risks:
  - Header guard name is unusual: `__INTEL_DP_HDCP___` with three trailing underscores; not broken by itself, but it stands out as typo-prone and inconsistent.
- Study notes:
  - No transport detail here; the `.c` file contains all interesting behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_link_training.c`
- Purpose: core DP link training implementation for i915, covering LTTPR detection, 8b/10b and 128b/132b training flows, fallback logic, and debugfs controls.
- Important symbols/config:
  - LTTPR capability management: `intel_dp_init_lttpr_and_dprx_caps()`, `intel_dp_lttpr_transparent_mode_enabled()`.
  - Training state helpers: `intel_dp_get_adjust_train()`, `intel_dp_program_link_training_pattern()`, `intel_dp_set_signal_levels()`.
  - Training engines:
    - 8b/10b: clock recovery + channel equalization on each PHY.
    - 128b/132b: `intel_dp_128b132b_lane_eq()` and `intel_dp_128b132b_lane_cds()`.
  - Top-level sequencing: `intel_dp_start_link_train()` / `intel_dp_stop_link_train()`.
  - Debugfs knobs: force link rate/lane count, force retrain/failure, read max params, retrain-disabled state.
- Dependencies:
  - DRM DP helpers for DPCD status parsing and LTTPR support.
  - Intel encoder callbacks like `set_signal_levels`, `set_link_train`, port/power/hotplug helpers, atomic state retry paths.
  - Platform/version checks drive TPS support, LTTPR probing, UHBR handling, and workaround behavior.
- Integration role:
  - Central DP/eDP training implementation used before active streaming.
  - Feeds link fallback policy into atomic modeset retry machinery.
  - Exposes debugfs interfaces that directly alter training policy/runtime state.
- Risks:
  - Mixed legacy and UHBR training logic is dense; shared state like `train_set[]`, `link.seq_train_failures`, and `use_max_params` affects fallback behavior across retries.
  - LTTPR mode switching is intentionally constrained on active links; misordering can destabilize existing connections.
  - Debugfs writes can force unsupported or fragile configs and may complicate debugging if left set.
- Study notes:
  - Start from `intel_dp_start_link_train()`, then branch into UHBR vs non-UHBR.
  - The fallback path (`intel_dp_get_link_train_fallback_values()` and scheduling retry work) is as important as the training algorithm itself.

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

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_mst.h`
- Purpose: public MST interface for encoder init/cleanup, topology-state plumbing, bandwidth checks, and probe helpers.
- Important symbols/config:
  - APIs for active-stream queries, master/slave transcoder checks, atomic state addition/checks, and MTP TU config computation.
- Dependencies:
  - Forward declarations only plus `linux/types.h`.
- Integration role:
  - Narrow API layer used by DP core, atomic code, and test/tunnel code to interact with MST-specific functionality.
- Risks:
  - None visible here; complexity sits in the implementation.
- Study notes:
  - The presence of `intel_dp_mtp_tu_compute_config()` here shows MST bandwidth allocation is reused outside just MST file-local code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.c`
- Purpose: implements DP compliance test handling and debugfs exposure for automated link/video/EDID/PHY test workflows.
- Important symbols/config:
  - State reset/request/config hooks: `intel_dp_test_reset()`, `intel_dp_test_request()`, `intel_dp_test_compute_config()`.
  - Autotest handlers: link training, video pattern, EDID read, PHY pattern.
  - PHY pattern application path: `intel_dp_process_phy_request()` and `intel_dp_phy_pattern_update()`.
  - Debugfs files: `i915_dp_test_data`, `i915_dp_test_type`, `i915_dp_test_active`.
- Dependencies:
  - DP DPCD helpers, link-training helpers, MST helper for choosing master transcoder, debugfs, connector iteration, raw EDID access.
- Integration role:
  - Adjusts normal mode selection/link limits to honor compliance-requested rate/lane/bpc.
  - Converts sink DPCD test requests into driver state and, for PHY tests, directly reprograms transmitter test patterns.
  - Exposes current compliance state to userspace through debugfs.
- Risks:
  - Several compliance paths set `test_active` to prevent userspace interference; state reset discipline matters.
  - PHY test path is explicitly “ad-hoc” and not fully integrated with normal modeset flow.
  - Some patterns are hardcoded instead of read from DPCD due to device limitations, so CTS behavior depends on those assumptions.
- Study notes:
  - This file is a good map of how DP CTS hooks into the normal driver pipeline without replacing it entirely.
  - Watch the difference between short-pulse handling (`intel_dp_test_short_pulse`) and full request parsing.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.h`
- Purpose: declarations for DP compliance-test hooks and debugfs registration.
- Important symbols/config:
  - Exposes reset, request parsing, config override, PHY test, short-pulse handling, and debugfs registration APIs.
- Dependencies:
  - Forward declarations only.
- Integration role:
  - Lets generic DP hotplug/modeset code call into compliance-test support when needed.
- Risks:
  - None visible in the header.
- Study notes:
  - The function list reflects the full lifecycle: request capture, config override, execution, cleanup/inspection.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_tunnel.c`
- Purpose: manages DP tunnel detection and bandwidth-allocation-mode integration, including inherited state handling across atomic commits and resume/suspend flows.
- Important symbols/config:
  - Tunnel lifecycle: `intel_dp_tunnel_detect()`, `disconnect()`, `destroy()`, `suspend()`, `resume()`.
  - Atomic BW bookkeeping: `intel_dp_tunnel_atomic_compute_stream_bw()`, `clear_stream_bw()`, `check_state()`, `check_link()`, `alloc_bw()`, inherited-state cleanup.
  - Manager init/cleanup: `intel_dp_tunnel_mgr_init()` / `cleanup()`.
  - Internal `intel_dp_tunnel_inherited_state` stores tunnel refs per pipe.
- Dependencies:
  - DRM DP tunnel manager/state APIs, Intel atomic state, link-training helpers for max link parameters, bandwidth-reduction helpers, active-pipe discovery.
- Integration role:
  - Extends DP connector handling when a tunnel device sits between source and sink and supports explicit bandwidth allocation.
  - Couples tunnel-required bandwidth to per-CRTC atomic state and global fallback logic.
  - Recomputes sink caps when tunnel state changes materially.
- Risks:
  - Tunnel state is split between live tunnel object, per-CRTC refs, and “inherited” state for already-active pipes; lifecycle bugs here would leak refs or leave stale BW allocations.
  - Resume path intentionally does a dummy DPRX cap read without replacing cached caps; ordering errors could desync tunnel manager vs sink state.
  - Atomic BW allocation decreases old BW first, then increases new BW; failures on increase queue retry work rather than guaranteeing immediate success.
- Study notes:
  - Start with `intel_dp_tunnel_detect()` and `intel_dp_tunnel_atomic_compute_stream_bw()` to see runtime vs atomic responsibilities.
  - This file is mostly control-plane logic around DRM tunnel APIs rather than raw DP transport.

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
