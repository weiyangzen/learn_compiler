## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.c`
- Purpose: top-level Qualcomm MSM DisplayPort/eDP platform driver; owns probe/remove, runtime PM, IRQ handling, HPD event sequencing, bridge callbacks, and wiring of AUX/link/panel/ctrl/audio submodules into DRM.
- Important symbols/configuration: `psr_enabled` module param gates PSR on capable sinks; `msm_dp_display_private` is the central state object; `msm_dp_desc_*` tables map DT compatibles and MMIO base addresses to controller IDs and `wide_bus_supported`; HPD/event state machines use `ST_*` and `EV_*` enums plus an 8-entry ring buffer.
- Dependencies/integration: binds into MSM KMS via `component_add()` and `priv->kms->dp[id]`; relies on `msm_dp_aux_*`, `msm_dp_link_*`, `msm_dp_panel_*`, `msm_dp_ctrl_*`, `msm_dp_audio_*`, DRM bridge/connector helpers, DP AUX bus population for eDP, and runtime PM/PHY APIs.
- Risks: HPD handling is highly stateful and split across IRQ context, a kthread, DRM atomic bridge hooks, and runtime PM; correctness depends on `event_mutex`, `event_lock`, `link_ready`, and `hpd_state` staying consistent. Several paths defer work by requeueing events with small delays, so ordering bugs are possible during fast plug/unplug or branch-device sink count changes.
- Study notes: trace the normal external DP flow as `probe -> bind -> hpd_enable -> IRQ -> event thread -> process_hpd_high -> bridge atomic enable`; for eDP, compare the always-present panel path where probe populates AUX bus and atomic enable/disable calls plug/unplug handlers directly. Mode validation also cross-links YUV420 and wide-bus behavior.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.h`
- Purpose: public DP display interface shared with the rest of the MSM DRM stack.
- Important symbols/configuration: `struct msm_dp` exposes only high-level DRM-facing state such as `connector`, `next_bridge`, `link_ready`, `power_on`, `is_edp`, audio handle, and `psr_supported`; `DP_MAX_PIXEL_CLK_KHZ` is the shared pixel-clock limit used in mode validation.
- Dependencies/integration: includes `dp_panel.h` and snapshot support; function declarations cover mode enumeration, video-test queries, audio completion signaling, PSR control, and debugfs setup.
- Risks: `struct msm_dp` is intentionally smaller than the private implementation, so callers must not assume it owns link/panel/ctrl internals; those remain in `msm_dp_display_private`.
- Study notes: use this header to understand what the bridge/connector layer is allowed to do without reaching into the display-private object.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.c`
- Purpose: DRM bridge/connector glue for MSM DP and eDP.
- Important symbols/configuration: `msm_dp_bridge_ops` implements detect, mode enumeration, atomic check/enable/disable, HPD hooks, debugfs, and DP-audio callbacks; `msm_edp_bridge_ops` specializes eDP for PSR/self-refresh and omits physical-detect/HPD/mode-probe assumptions; `msm_dp_bridge_init()` sets bridge ops/flags and optionally attaches a downstream bridge.
- Dependencies/integration: sits between generic DRM and `dp_display.c`; calls `msm_dp_display_get_modes`, `msm_dp_display_set_psr`, `msm_dp_bridge_*` helpers, and uses `drm_bridge_connector_init()` for connector creation.
- Risks: DP atomic check rejects disable/reconfigure attempts after unplug by returning `-ENOTCONN`, explicitly working around DRM pipeline state mismatches. eDP PSR paths depend on correct old/new CRTC self-refresh state transitions.
- Study notes: compare DP vs eDP bridge op sets; the split explains why eDP mode validation is permissive and why HPD/detect are only enabled for pluggable DP.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.h`
- Purpose: bridge-layer definitions and exported bridge helpers.
- Important symbols/configuration: `struct msm_dp_bridge` wraps `struct drm_bridge` with an `msm_dp` pointer; `to_dp_bridge()` is the common cast helper.
- Dependencies/integration: exposes bridge init, connector init, atomic hooks, mode-set/validation, and HPD helpers used across DP display and DRM glue.
- Risks: this header defines the public bridge ABI for this subdirectory; any bridge callback signature change propagates broadly.
- Study notes: useful as the map of which `dp_display.c` entry points are consumed by the DRM bridge layer.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.c`
- Purpose: sink-request parsing and link-level policy for AUX/DPCD-driven DP training, compliance tests, sink count changes, PSR status, lane-map DT parsing, and power-state management.
- Important symbols/configuration: `msm_dp_link_private` stores AUX, parsed request state, cached link status, and the exported `msm_dp_link`; helpers parse automated test requests (`DP_TEST_*`), timing fields, PHY patterns, audio test parameters, and voltage/pre-emphasis adjustments; `msm_dp_link_process_request()` is the main IRQ-HPD parser.
- Dependencies/integration: relies heavily on `drm_dp_helper` DPCD helpers and validation helpers from `dp_panel.h`; feeds results to display/ctrl/panel code through `msm_dp_link.sink_request`, `test_video`, `test_audio`, `phy_params`, and `link_params`.
- Risks: many code paths intentionally treat “no actionable request” as `-EINVAL`, so callers must distinguish “not applicable” from hard failure. Compliance-test parsing is DPCD-field heavy; malformed sink values can push uncommon code paths.
- Study notes: read `msm_dp_link_process_request()` as a priority ladder: EDID read, downstream-port change, retrain, PHY test, PSR issues, link-status update, then video/audio test fallbacks. The DT lane-map code also matters for ABI-like hardware programming of logical-to-physical lanes.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_link.h`
- Purpose: exported DP link state, constants, and helper APIs.
- Important symbols/configuration: defines `struct msm_dp_link_info`, `msm_dp_link_test_video`, `msm_dp_link_test_audio`, `msm_dp_link_phy_params`, and top-level `struct msm_dp_link`; constants include `DS_PORT_STATUS_CHANGED`, `DP_TEST_BIT_DEPTH_UNKNOWN`, `DP_MAX_NUM_DP_LANES`, and `DP_TRAIN_LEVEL_MAX`.
- Dependencies/integration: included by panel/display code so those layers can consume parsed sink requests, negotiated link parameters, and lane mapping.
- Risks: `struct msm_dp_link` is mutable shared state across training, testing, and runtime HPD handling; callers need to respect ownership patterns established in `dp_link.c`.
- Study notes: the inline `msm_dp_link_bit_depth_to_bpp()` and the exported APIs show which test-mode concepts leak upward into panel and display logic.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.c`
- Purpose: sink capability discovery, EDID handling, panel timing programming, VSC SDP handling for YUV420, PSR capability reads, and internal test-pattern generation.
- Important symbols/configuration: `msm_dp_panel_private` ties AUX/link/MMIO together; `msm_dp_panel_read_dpcd()` negotiates link rate/lane count with DT and LTTPR limits, including eDP 1.4 `SUPPORTED_LINK_RATES`; `msm_dp_panel_timing_cfg()` programs link/interface timing registers and optionally enables VSC SDP for YUV420.
- Dependencies/integration: depends on AUX and link state from `dp_link.c`, register definitions from `dp_reg.h`, SDP packing helpers from `dp_utils.c`, and DRM EDID/DDC helpers. `dp_display.c` uses it for sink-cap reads, mode-bpp selection, and sink-test handling.
- Risks: EDID failure is partially tolerated and reinterpreted as disconnect if AUX reports link loss; link-rate negotiation mixes sink caps, DT ceilings, and LTTPR ceilings, so debugging mode-limit issues requires checking all three sources. Timing and SDP programming are raw register writes, so hardware-version differences matter.
- Study notes: follow `read_sink_caps -> init_panel_info -> timing_cfg` for normal setup. The YUV420 path is notable because it couples bridge mode-set decisions to SDP generation and `MMSS_DP_INTF_CONFIG` wide-bus programming.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.h`
- Purpose: shared panel-facing types and exported APIs.
- Important symbols/configuration: `struct msm_dp_display_mode` carries the adjusted DRM mode plus derived polarity flags, bpp, and YUV420 selection; `struct msm_dp_panel` stores raw DPCD, downstream-port info, negotiated link info, EDID, PSR caps, test flags, VSC-SDP support, and hardware revision.
- Dependencies/integration: includes AUX/link types and exposes timing, sink-cap, mode, TPG, VSC-SDP, and teardown helpers used by display/ctrl code.
- Risks: `is_link_rate_valid()` and `is_lane_count_valid()` only whitelist common DP bandwidth codes and lane counts; new link modes would require explicit extension here.
- Study notes: this header is the contract between sink-cap parsing and controller programming; `msm_dp_panel` is the layer where abstract mode info becomes DP-specific link constraints.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_reg.h`
- Purpose: register and bitfield catalog for the MSM DP block, including TX core, HPD, AUX, link, audio, SDP, PSR, test-pattern, and some HDCP-related addresses.
- Important symbols/configuration: defines hardware-version constants, interrupt/status bits, HPD masks, link-control/configuration fields, VSC/SDP registers, interface timing registers, PSR controls, and flush-mode helpers using `FIELD_PREP`.
- Dependencies/integration: consumed across DP aux/link/panel/display/ctrl code for MMIO programming and status decoding.
- Risks: this header is effectively the hardware ABI; incorrect offsets or reused masks would silently corrupt register programming. A few sections mix generations and functional blocks, so call sites must know which base region they are programming.
- Study notes: keep this open when reading `dp_panel.c` and the unseen controller code; it explains why link and interface blocks are separately ioremapped in `dp_display.c`.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.c`
- Purpose: utility helpers for SDP header parity generation and packing.
- Important symbols/configuration: `msm_dp_utils_get_g0_value()`, `msm_dp_utils_get_g1_value()`, and `msm_dp_utils_calculate_parity()` implement nibble-based parity generation; `msm_dp_utils_pack_sdp_header()` packs four header bytes plus parity into two 32-bit words.
- Dependencies/integration: used by `dp_panel.c` when programming VSC SDP payload headers into generic SDP registers.
- Risks: parity math is compact and hardware-format specific; wrong bit ordering would produce syntactically invalid SDPs while looking superficially correct.
- Study notes: this file is small but relevant for YUV420/VSC support added in newer hardware paths.

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.h`
- Purpose: declarations and bitfield definitions for SDP header packing.
- Important symbols/configuration: defines byte/parity bit positions and masks `HEADER_*_MASK` / `PARITY_*_MASK`; declares parity and pack helpers.
- Dependencies/integration: shared only where SDP headers must be assembled for DP generic packet registers.
- Risks: mask definitions are tightly coupled to the register packing expected by `dp_panel.c`.
- Study notes: read alongside `dp_utils.c`; it is purely format support, not transport logic.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.c`
- Purpose: top-level MSM DSI platform driver wrapper around host/PHY/manager subsystems.
- Important symbols/configuration: helper accessors expose command/video mode, DSC config, and wide-bus status; `dsi_init()` allocates `struct msm_dsi`, initializes the host, finds the PHY, and registers with the DSI manager; bind/unbind integrate with MSM KMS and optionally attach an external bridge.
- Dependencies/integration: relies on `msm_dsi_host_*`, `msm_dsi_manager_*`, PHY driver registration, runtime PM ops, and DRM component framework. `msm_dsi_modeset_init()` delegates connector/bridge creation to the manager.
- Risks: probe intentionally suppresses `-ENODEV` to tolerate unconnected ports; destroy paths must handle partially initialized objects. Bonded/slave DSI intentionally skips connector creation, so lifecycle differs by topology.
- Study notes: this file is the orchestration shell; most real behavior lives in `dsi_host.c` and `dsi_manager.c`.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.h`
- Purpose: public DSI subsystem interface shared across host, manager, PHY, and callers.
- Important symbols/configuration: `struct msm_dsi` carries device/host/PHY/bridge identity; constants `DSI_0`, `DSI_1`, `DSI_MAX`; large API surface for manager registration, command transfer, host power/transfer/modeset helpers, PHY control, and snapshot/test-pattern support.
- Dependencies/integration: includes DRM bridge/CRTC/MIPI DSI types and snapshot support; serves as the internal ABI for the DSI stack in this driver tree.
- Risks: many subsystems depend on these prototypes and semantic contracts, especially paired prepare/restore transfer APIs and power-on/off sequencing.
- Study notes: use this header to understand layering: manager coordinates multi-host topology, host handles controller registers/packets, PHY handles clocks/electrical setup.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.c`
- Purpose: SoC/version configuration database for MSM DSI host blocks.
- Important symbols/configuration: per-platform `msm_dsi_config` tables define regulator bulk supplies, bus clock names, register shift, and controller base-address variants; `msm_dsi_host_cfg_ops` tables choose version-specific clock, DMA-buffer, and rate-calculation behavior; `dsi_cfg_handlers[]` maps `(major, minor)` hardware versions to config+ops.
- Dependencies/integration: consumed by `dsi_host.c` after runtime version detection to parameterize probe and controller behavior.
- Risks: base-address lists and version mappings are hardware-selection logic; a missing or wrong entry will misidentify controllers or choose incompatible ops. The lookup walks backward, so later entries override earlier ones for exact matches.
- Study notes: this is the data-driven half of DSI host bring-up; compare with `dsi_get_version()` and `dsi_host_get_id()` in `dsi_host.c`.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.h`
- Purpose: DSI configuration/ops type definitions and hardware-version constants.
- Important symbols/configuration: enumerates supported major/minor revisions, `DSI_6G_REG_SHIFT`, `VARIANTS_MAX`, and structs `msm_dsi_config`, `msm_dsi_host_cfg_ops`, `msm_dsi_cfg_handler`.
- Dependencies/integration: shared between the static config database and the DSI host implementation.
- Risks: revision constants are part of version dispatch; incorrect values break config selection even if runtime version probing succeeds.
- Study notes: the presence of both `cfg` and `ops` in one handler is key: one chooses board resources, the other chooses controller behavior.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_host.c`
- Purpose: full DSI controller implementation: version probing, DT parsing, clock/regulator/IRQ setup, MIPI DSI host registration, transfer engine, timing programming, DSC handling, power sequencing, error handling, snapshots, and test-pattern generation.
- Important symbols/configuration: `struct msm_dsi_host` is the main state object; `dsi_get_config()` combines runtime register probing with `msm_dsi_cfg_get()`; `dsi_ctrl_enable()`, `dsi_timing_setup()`, and `msm_dsi_host_power_on()` program the controller; command I/O flows through `msm_dsi_host_xfer_prepare()`, `dsi_cmds2buf_tx()`, `msm_dsi_host_cmd_rx()`, and DMA-trigger helpers.
- Dependencies/integration: depends on config tables from `dsi_cfg.c`, manager callbacks for synchronized/bonded transfers, PHY APIs for mode/reset/clock requests, OPP and clk/regulator frameworks, DRM DSC helpers, and DT graph parsing for lane maps and TE source.
- Risks: this file mixes several hardware generations and modes. Sensitive areas include register-shift detection, multi-stage long-read RX assembly, DSC timing adjustment, bonded-DSI clock math, and error IRQ recovery via workqueue reset. Power sequencing spans regulators, runtime PM, pinctrl, and clocks; partial failures have dedicated unwind paths.
- Study notes: good reading order is `msm_dsi_host_init()` -> `dsi_get_config()` -> DT/clock setup -> power-on path -> transfer path. The DSC/wide-bus logic is split across mode validation, pixel/byte clock math, `dsi_ctrl_enable()`, and `dsi_timing_setup()`.

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_manager.c`
- Purpose: global coordinator for single-DSI and bonded dual-DSI topologies, including bridge integration, shared PHY/host sequencing, synchronized command transfers, and topology discovery from DT.
- Important symbols/configuration: `msm_dsi_manager` singleton tracks up to two DSIs, bonded/sync mode, and which link is master; helper macros like `IS_BONDED_DSI()` and `IS_MASTER_DSI_LINK()` drive most branching; `dsi_mgr_bridge_*` functions implement the DRM bridge for DSI outputs.
- Dependencies/integration: consumes host and PHY APIs from `dsi_host.c`/`dsi.h`, creates a bridge connector, and attaches downstream panel/bridge via `msm_dsi->next_bridge`. Command transfers fan out through `msm_dsi_manager_cmd_xfer()` and `_trigger()`.
- Risks: global singleton state means registration order and teardown must stay consistent. Bonded DSI has asymmetric rules: only master creates/controls the external bridge path, but both hosts/PHYs may need power, mode, IRQ, and command sequencing. Sync mode suppresses some transfers on `DSI_0`, so debugging requires knowing the topology.
- Study notes: this file explains how one DRM encoder can drive one or two DSI controllers. Trace `msm_dsi_manager_register()` and bridge `pre_enable/post_disable` for the topology-dependent lifecycle.
