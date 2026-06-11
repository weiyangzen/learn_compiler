## `sources/bpf-next/include/drm/bridge/dw_hdmi.h`
- Purpose: platform-facing public header for Synopsys DesignWare HDMI bridge integration. It defines platform configuration tables, PHY callback contracts, audio control hooks, and the exported lifecycle/control entry points for `dw_hdmi`.
- Important symbols: `dw_hdmi_plat_data` is the central integration struct; it carries bus encoding, optional mode validation, audio callbacks, PHY callbacks/data, Synopsys PHY lookup tables (`dw_hdmi_mpll_config`, `dw_hdmi_curr_ctrl`, `dw_hdmi_phy_config`), and policy bits like `ycbcr_420_allowed` and `disable_cec`. `dw_hdmi_phy_ops` abstracts vendor PHY implementations. The input-format DOC block is effectively an ABI contract for valid media bus formats/YCbCr encodings.
- Dependencies/integration: depends on DRM core types (`drm_display_info`, `drm_display_mode`, `drm_encoder`, connector status enums), `regmap`, platform devices, and HDMI codec glue via `<sound/hdmi-codec.h>`. Platform drivers provide `dw_hdmi_plat_data` then call `dw_hdmi_probe()/bind()`.
- Risks: many callbacks are optional, so implementations must know which paths the core expects to be non-NULL. PHY tuning tables are resolution-indexed (`DW_HDMI_RES_*`); mismatched table coverage or clock bins would cause mode-specific failures. Audio state setters imply ordering sensitivity before `dw_hdmi_audio_enable()`.
- Study notes: distinguish generic core entry points (`probe/bind/remove/unbind/resume`) from platform-provided hooks; the bus-format helper `dw_hdmi_bus_fmt_is_420()` and TMDS ratio setter show where color format and clocking policy meet link programming.

## `sources/bpf-next/include/drm/bridge/dw_hdmi_qp.h`
- Purpose: smaller public API for the newer DesignWare HDMI QP block, focused on platform PHY integration and bind/suspend/resume.
- Important symbols: `dw_hdmi_qp_plat_data` defines PHY ops/data, IRQ lines, reference clock rate, supported output format bitmask, and `max_bpc`. `dw_hdmi_qp_phy_ops` mirrors the older HDMI PHY interface but is reduced.
- Dependencies/integration: consumes DRM encoder and connector-status concepts plus Linux device/platform-device types. Platform code binds the controller with `dw_hdmi_qp_bind()`.
- Risks: capability fields are policy-critical but lightly typed; `supported_formats` is only documented as a `drm_output_color_format` bitmask, so callers must match enum-to-bit usage exactly. IRQ ownership boundaries are not expressed here.
- Study notes: compare with `dw_hdmi.h`; QP integration is leaner and pushes more policy into simple caps instead of large per-clock configuration tables.

## `sources/bpf-next/include/drm/bridge/dw_mipi_dsi.h`
- Purpose: public interface for Synopsys DW MIPI DSI host/bridge integration.
- Important symbols: `dw_mipi_dsi_plat_data` carries MMIO base, lane limits, mode validation/fixup hooks, input bus format negotiation, PHY ops, host attach/detach ops, and opaque `priv_data`. `dw_mipi_dsi_phy_ops` exposes lane-rate, timing, and escape-clock calculation hooks.
- Dependencies/integration: tightly tied to DRM bridge/atomic/connector/CRTC types and MIPI DSI device registration. Platform drivers probe the core and later bind it to an encoder; `dw_mipi_dsi_set_slave()` supports multi-host pairing.
- Risks: the interface splits responsibility across mode validation, PHY rate calculation, and input bus format selection, so mismatches between these callbacks can create accepted-but-unprogrammable modes. `base` is raw `void __iomem *`, so resource ownership/lifetime is external.
- Study notes: `get_input_bus_fmts()` is the main bridge-chain negotiation point; track it together with `mode_valid()` when studying format conversion behavior.

## `sources/bpf-next/include/drm/bridge/dw_mipi_dsi2.h`
- Purpose: public interface for the newer DW MIPI DSI2 block, similar to DSI1 but with explicit PHY interface typing and `regmap`-based register access.
- Important symbols: `enum dw_mipi_dsi2_phy_type` and `dw_mipi_dsi2_phy_iface` expose D-PHY vs C-PHY and PPI width, which is new relative to DSI1. `dw_mipi_dsi2_plat_data` parallels the DSI1 platform data layout.
- Dependencies/integration: uses DRM bridge atomic types, MIPI DSI device hooks, and `regmap` instead of a raw base pointer. Platform code probes, binds to an encoder, and unbinds/removes similarly to DSI1.
- Risks: PHY interface details are delegated to `get_interface()`, so downstream code must not assume D-PHY semantics. Capability/model negotiation spans both `mode_valid()` and PHY callback results.
- Study notes: this header is best read as a generational refinement of `dw_mipi_dsi.h`: same architectural seams, but stronger abstraction for PHY transport and register access.

## `sources/bpf-next/include/drm/bridge/imx.h`
- Purpose: minimal i.MX DRM bridge helper declaration.
- Important symbols: single API `devm_imx_drm_legacy_bridge()` that resolves a legacy bridge from device tree node plus `type`.
- Dependencies/integration: integrates Linux device/devicetree with DRM bridge objects and devm-managed lifetime.
- Risks: `type` is an unscoped integer here; callers must know the accepted values from elsewhere.
- Study notes: this header is just an adapter seam; all behavior lives in implementation and in the meaning of the `type` enum outside this file.

## `sources/bpf-next/include/drm/bridge/inno_hdmi.h`
- Purpose: public binding interface for an Innosilicon HDMI bridge.
- Important symbols: `inno_hdmi_plat_data` provides platform ops and PHY configuration tables; `inno_hdmi_phy_config` maps `pixelclock` to `pre_emphasis` and `voltage_level_control`. `inno_hdmi_plat_ops.enable()` is the only platform callback exposed here.
- Dependencies/integration: uses DRM encoder/mode types and generic `struct device`. Binding occurs through `inno_hdmi_bind()`.
- Risks: `phy_configs` and `default_phy_config` are mutable pointers, not `const`, so ownership and accidental modification are a concern. The very small callback surface suggests most policy is implicit in the implementation.
- Study notes: unlike DW HDMI headers, this API is intentionally narrow; signal tuning table selection by pixel clock appears to be the main platform responsibility.

## `sources/bpf-next/include/drm/bridge/mhl.h`
- Purpose: protocol constant/structure header for MHL/MHL3 control, capabilities, MSC messages, burst payloads, and MHL3 infoframe metadata.
- Important symbols: dense register-offset enums/macros for device capabilities/status/interrupts (`MHL_DCAP_*`, `MHL_DST_*`, `MHL_XDS_*`, `MHL_INT_*`), command/message enums (`MHL_*`, `MHL_MSC_MSG_*`), burst IDs, and packed payload structs such as `mhl3_burst_header`, `mhl_burst_bits_per_pixel_fmt`, and `mhl3_infoframe`.
- Dependencies/integration: only requires Linux integer/endian types, so it is designed as a shared protocol description consumed by bridge, HDMI, or CBUS code.
- Risks: this is effectively wire-format ABI. Many fields are packed and endian-annotated; misuse of `__be16`/`__le16`, checksum handling, or bitmask interpretation will break interoperability. Several enums rely on sequential values matching register offsets.
- Study notes: separate the file mentally into four layers: capabilities/status registers, MSC transaction opcodes, burst payload formats, and MHL3 video/infoframe metadata.

## `sources/bpf-next/include/drm/bridge/samsung-dsim.h`
- Purpose: public internal header for Samsung/Exynos/i.MX Samsung-DSIM host drivers, exposing controller state structures, SoC capability tables, and probe/remove/PM entry points.
- Important symbols: `samsung_dsim` is the live device state container; it embeds `mipi_dsi_host`, `drm_bridge`, clocks/regulators/PHY/GPIO handles, mode/rate fields, transfer queue state, and platform/driver data pointers. `samsung_dsim_driver_data` encodes large SoC register/capability differences via offsets, feature bits, and PLL limits. `samsung_dsim_host_ops` abstracts host registration and panel attach/detach.
- Dependencies/integration: pulls in GPIO, regulator, DRM bridge/MIPI DSI/OF helpers, IRQ return type, clocks, PHY, and completion/list/spinlock primitives from the kernel.
- Risks: `state` is a bitmask with several lifecycle flags; incorrect transitions can break command-vs-video mode behavior. The transfer structure suggests asynchronous FIFO/protocol handling with concurrency around `transfer_list`. Capability data is highly hardware-specific and easy to mismatch to `hw_type`.
- Study notes: start with `samsung_dsim` field groups: bus-facing objects, hardware resources, negotiated link settings, synchronization, then SoC description. `samsung_dsim_hw_is_exynos()` is a quick clue for conditional behavior split.

## `sources/bpf-next/include/drm/clients/drm_client_setup.h`
- Purpose: optional helper API for setting up DRM client display pipelines with a chosen pixel format/color mode.
- Important symbols: `drm_client_setup()`, `drm_client_setup_with_fourcc()`, and `drm_client_setup_with_color_mode()`. When `CONFIG_DRM_CLIENT_SETUP` is off, they compile to no-op inline stubs.
- Dependencies/integration: depends on `drm_device` and `drm_format_info`; this is a small Kconfig-gated convenience surface for client drivers/helpers.
- Risks: callers must tolerate silent no-op behavior in disabled builds. That makes success conditional on config, not call-site logic.
- Study notes: treat this as policy glue, not hardware programming API; the important detail is the compile-time fallback pattern.

## `sources/bpf-next/include/drm/display/drm_dp.h`
- Purpose: canonical DisplayPort/DPCD protocol definition header. It provides register addresses, bit definitions, packet structs, protocol enums, and constant sizes used across the DRM DP stack.
- Important symbols: massive DPCD map (`DP_*` addresses/macros), AUX protocol opcodes/replies, training and status bits, DSC/FEC/PSR/Panel Replay/PCON/HDCP/tunneling/LTTPR definitions, sideband message constants, SDP packet structs (`dp_sdp_header`, `dp_sdp`), and semantic enums for pixel format, colorimetry, dynamic range, content type, and adaptive-sync operation mode.
- Dependencies/integration: foundational include for DP helpers, AUX transport, MST, DSC, HDCP, tunnel, and sink/branch capability parsing. Most later headers in this manifest build directly on its macros and struct layout.
- Risks: this file defines protocol ABI. Numeric correctness matters more than code style. There is duplicate `#define DP_TEST_MISC0 0x232`, which is benign only because the value matches; this kind of repetition is a maintenance hazard. Many helpers elsewhere depend on array indexing relative to base offsets defined here.
- Study notes: read in layers: AUX basics, receiver caps, link config/status, downstream/branch/PCON/HDCP extensions, then payload structs/enums. The offset arithmetic macros for LTTPR/FEC regions are especially important for advanced link training paths.

## `sources/bpf-next/include/drm/display/drm_dp_aux_bus.h`
- Purpose: defines a Linux bus model for devices discovered behind a DP AUX channel, mainly eDP/DP AUX endpoints like panels.
- Important symbols: `dp_aux_ep_device` wraps `struct device` plus backpointer to `drm_dp_aux`; `dp_aux_ep_driver` defines probe/remove/shutdown callbacks. Population helpers (`of_dp_aux_populate_bus`, `devm_*`, depopulate) create child devices from DT. Deprecated compatibility wrappers preserve older semantics.
- Dependencies/integration: depends on Linux device model, module tables, OF population, and `drm_dp_aux`. Driver registration uses `__dp_aux_dp_driver_register()`.
- Risks: old API wrappers normalize `-ENODEV` to success, which can mask the distinction between “no children” and “bus setup succeeded.” Endpoint drivers must use the specialized conversion helpers, not raw container assumptions.
- Study notes: this is infrastructure, not transport logic; the key concept is representing AUX-side children as a proper bus rather than ad hoc panel lookup.

## `sources/bpf-next/include/drm/display/drm_dp_dual_mode_helper.h`
- Purpose: helper API for DP++ dual-mode adapters and LSPCON devices accessed over DDC/I2C.
- Important symbols: register offsets for adapter ID/capability/control, `enum drm_dp_dual_mode_type`, `enum drm_lspcon_mode`, raw read/write helpers, detection, max-TMDS query, TMDS output control, and LSPCON mode getters/setters.
- Dependencies/integration: uses `i2c_adapter`, `drm_device`, and device-type logging/policy in higher-level HDMI/DP bridge code.
- Risks: detection must account for ambiguous “unknown/type1 DVI” cases; the header documents that some fields are optional by adapter generation. LSPCON uses a reserved bit (`DP_DUAL_MODE_TYPE_HAS_DPCD`) for extra semantics, so generic adapter code must be careful.
- Study notes: distinguish passive DP++ adapters from active LSPCON protocol converters; both share the same register space here but have different feature surfaces.

## `sources/bpf-next/include/drm/display/drm_dp_helper.h`
- Purpose: main helper API for DisplayPort link training, DPCD/AUX access, downstream capability parsing, backlight, CEC-over-AUX, PCON, bandwidth math, and generic DP utility logic.
- Important symbols: `drm_dp_aux` is the core runtime object, with transport callback, optional `wait_hpd_asserted`, DDC adapter, counters, CEC state, and remote/power/probe flags. The header exposes many small capability inline helpers, DPCD read/write convenience wrappers, LTTPR/FEC/DSC helpers, backlight helpers, and PCON/CRC/bandwidth APIs. `drm_dp_vsc_sdp` and `drm_dp_as_sdp` describe higher-level SDP metadata.
- Dependencies/integration: builds directly on `drm_dp.h`; ties together DRM connectors, CRTCs, panels, I2C-over-AUX, CEC, and EDID handling. `drm_dp_aux_register()` exposes a DDC adapter to the rest of DRM.
- Risks: `transfer()` has strict semantics: only `reply` may be modified, partial transfers become `-EPROTO`, and callbacks may be invoked even when device/panel power state is inconvenient. The byte-by-byte fallback in `drm_dp_dpcd_read_data()` is a compatibility workaround that can hide marginal hardware behavior and increase latency. Many features are Kconfig-gated with stubbed success/no-op fallbacks.
- Study notes: understand three layers separately: AUX transport contract, capability parsing/link training helpers, and optional feature stacks (backlight, CEC, PCON, CRC). The inline helpers document expected DPCD interpretation very clearly.

## `sources/bpf-next/include/drm/display/drm_dp_mst_helper.h`
- Purpose: full public/internal helper surface for DisplayPort MST topology discovery, sideband messaging, payload allocation, and atomic-state integration.
- Important symbols: topology objects `drm_dp_mst_topology_mgr`, `drm_dp_mst_branch`, and `drm_dp_mst_port`; sideband TX/RX/header/body structs for request/reply parsing; atomic state objects `drm_dp_mst_topology_state` and `drm_dp_mst_atomic_payload`; iteration macros for MST private objects in atomic state. The manager embeds locks, work items, AUX pointer, cached DPCD, payload bookkeeping, and delayed-destroy queues.
- Dependencies/integration: depends on DP helper/AUX infrastructure, DRM atomic/private state, connectors, fixed-point arithmetic, workqueues, and Linux reference counting. Driver callbacks create connectors and optionally poll HPD IRQ state during synchronous waits.
- Risks: lifetime/concurrency is the dominant risk. There are separate topology refs and malloc refs, multiple locks (`lock`, `probe_lock`, `qlock`, `up_req_lock`, delayed-destroy lock), plus workqueue-based destruction to avoid lock inversion. Payload start slots are explicitly undefined at atomic-check time, so drivers must follow the documented sequencing rules.
- Study notes: study this header in four passes: topology data model, sideband message model, manager/workqueue/locking model, then atomic payload/state model. The comments are unusually explicit and are part of the API contract.

## `sources/bpf-next/include/drm/display/drm_dp_tunnel.h`
- Purpose: optional helper API for DP tunneling bandwidth management and atomic accounting, compiled in under `CONFIG_DRM_DISPLAY_DP_TUNNEL`.
- Important symbols: ref wrapper `drm_dp_tunnel_ref`, runtime APIs for detect/destroy/update/IRQ handling/BW allocation, query helpers for max DPRX rate/lane count/available BW, and atomic helpers to set per-stream bandwidth and validate state. The disabled-config branch returns `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, or trivial defaults.
- Dependencies/integration: interacts with `drm_dp_aux`, DRM device, DRM atomic state, and an opaque tunnel manager/state implementation outside this header.
- Risks: callers must handle both compile-time stubs and runtime detection failure. Reference management is explicit; forgetting `drm_dp_tunnel_ref_put()` would leak tracker state in enabled builds.
- Study notes: the API suggests DP tunnel bandwidth is managed like another DRM private atomic resource, parallel to MST but distinct from it.

## `sources/bpf-next/include/drm/display/drm_dsc.h`
- Purpose: core data-model/header definitions for VESA DSC configuration and Picture Parameter Set serialization.
- Important symbols: DSC constants, `drm_dsc_rc_range_parameters`, `drm_dsc_config` (full encoder configuration model), `drm_dsc_picture_parameter_set` (wire-format packed PPS fields), and `drm_dsc_pps_infoframe` (DP SDP header plus PPS payload).
- Dependencies/integration: includes `drm_dp.h` because DSC PPS delivery is embedded in DP SDP framing. Used by DSC computation helpers and DP/HDMI compression programming paths.
- Risks: `drm_dsc_picture_parameter_set` is wire-format ABI with many big-endian multi-byte fields and split-bit encodings. `drm_dsc_config` has many interdependent fields; inconsistent setup can yield invalid PPS packing even if types compile.
- Study notes: separate “semantic config” (`drm_dsc_config`) from “serialized PPS” (`drm_dsc_picture_parameter_set`). The field comments map directly to spec bitfields and are the main value of this header.

## `sources/bpf-next/include/drm/display/drm_dsc_helper.h`
- Purpose: helper API for computing DSC constants, RC parameters, PPS packing, and debug dumping.
- Important symbols: `enum drm_dsc_params_type` selects canned parameter sets (`1_2_444`, legacy `1_1_PRE_SCR`, `1_2_422`, `1_2_420`). Exported helpers cover PPS header init, RC buffer sizing, constant population, threshold setup, RC parameter computation, and config dumping.
- Dependencies/integration: pure helper layer on top of `drm_dsc.h`; intended for encoder drivers that need a valid DSC config/PPS.
- Risks: correctness depends on choosing the right `drm_dsc_params_type` for the transport/colorspace. The API exposes many stepwise mutators, so callers must follow the expected setup order.
- Study notes: this header is the procedural counterpart to `drm_dsc.h`; use it to turn a partially filled `drm_dsc_config` into a packed PPS.

## `sources/bpf-next/include/drm/display/drm_hdcp.h`
- Purpose: shared HDCP 1.4/2.2 constants, register offsets, message layouts, timing values, and utility macros across HDMI/DVI/DP implementations.
- Important symbols: protocol lengths and masks, DDC register offsets, full set of HDCP2.2 message IDs and packed structs (`hdcp2_ake_*`, `hdcp2_lc_*`, `hdcp2_ske_*`, repeater messages), timeout constants, SRM-related constants, and 24-bit endian conversion helpers.
- Dependencies/integration: only uses Linux integer/endian types, so it acts as a transport-neutral protocol description used by DRM connector/bridge implementations and helper code.
- Risks: all packed structs are wire format; message size, timeout, and endianness errors will break authentication. Some macros decode status bytes bit-by-bit, so incorrect byte ordering from transport layers is a common failure mode.
- Study notes: split study between HDCP1.x DDC register model and HDCP2.2 message model; the latter is much more structured and message-driven.

## `sources/bpf-next/include/drm/display/drm_hdcp_helper.h`
- Purpose: small helper interface around HDCP policy exposed to DRM connectors.
- Important symbols: revoked-KSV checking, attachment of the content-protection property, and content-protection state updates.
- Dependencies/integration: sits above `drm_hdcp.h`, integrating with `drm_device` and `drm_connector`.
- Risks: this file is policy surface only; real correctness depends on implementations feeding it validated HDCP state and KSV lists.
- Study notes: likely consumed by connector drivers that implement HDCP state machines elsewhere and need common property handling.

## `sources/bpf-next/include/drm/display/drm_hdmi_audio_helper.h`
- Purpose: helper API for attaching HDMI audio capabilities to DRM connectors and notifying plug state changes.
- Important symbols: `drm_connector_hdmi_audio_init()` wires a connector to an HDMI codec device with channel/format/SPDIF capability metadata; `drm_connector_hdmi_audio_plugged_notify()` propagates hotplug state.
- Dependencies/integration: ties DRM connectors to a codec-side function table (`drm_connector_hdmi_audio_funcs`, defined elsewhere) and Linux `struct device`.
- Risks: capabilities passed here become user-visible/codec-visible contract; wrong `max_i2s_playback_channels`, `i2s_formats`, or `sound_dai_port` will misdescribe hardware.
- Study notes: this is connector-centric glue, not PCM-stream programming; it complements lower-level bridge-specific audio enable/disable hooks like those in `dw_hdmi.h`.

## `sources/bpf-next/include/drm/display/drm_hdmi_cec_helper.h`
- Purpose: helper API for binding HDMI CEC hardware to DRM connectors and delivering CEC TX/RX events.
- Important symbols: `drm_connector_hdmi_cec_funcs` defines the hardware ops contract (`init`, `uninit`, `enable`, `log_addr`, `transmit`). Registration and event APIs cover adapter creation, receive path, transmit completion, and optional notifier registration.
- Dependencies/integration: integrates DRM connectors with CEC core types (`cec_msg`) and Linux devices. The notifier helper is Kconfig-gated.
- Risks: TX completion APIs expose fine-grained error counters; drivers must report them accurately for CEC core behavior. Logical-address programming may be called multiple times, which hardware support must tolerate.
- Study notes: compare with DP AUX CEC support in `drm_dp_helper.h`; this is the native-HDMI side of the same feature area.

## `sources/bpf-next/include/drm/display/drm_hdmi_helper.h`
- Purpose: generic HDMI infoframe, mode clock, and ACR computation helpers for DRM connectors/encoders.
- Important symbols: AVI infoframe population helpers for colorimetry/bars/content type, HDR metadata packing, `drm_hdmi_compute_mode_clock()` for TMDS-character-rate style calculations, and `drm_hdmi_acr_get_n_cts()` for audio clock regeneration parameters.
- Dependencies/integration: depends on Linux HDMI infoframe structs plus DRM connector state, display mode, and output color format enums.
- Risks: helper results are sensitive to connector state fields such as colorspace and HDR metadata; callers must ensure those states were validated first. Clock computation must match transport mode (bpc/color format) exactly.
- Study notes: this header is about derived metadata/timing math, not link bring-up. It is likely used during atomic check/enable phases.

## `sources/bpf-next/include/drm/display/drm_hdmi_state_helper.h`
- Purpose: HDMI-specific connector atomic-state helper surface.
- Important symbols: connector reset/check helpers, audio infoframe update/clear, bulk infoframe update, hotplug/force handling, and `drm_hdmi_connector_mode_valid()`.
- Dependencies/integration: operates on DRM atomic state, connectors, connector state, display modes, and HDMI audio infoframe structures.
- Risks: this is state-machine glue; drivers relying on it must honor the expected ordering between connector reset, validation, infoframe updates, and hotplug propagation.
- Study notes: pair this with `drm_hdmi_helper.h`: state helper manages when connector HDMI state changes; HDMI helper computes the actual frame contents and clocks.

## `sources/bpf-next/include/drm/display/drm_scdc.h`
- Purpose: register map and bit definitions for HDMI 2.x Status and Control Data Channel (SCDC).
- Important symbols: offsets for sink/source version, update flags, TMDS config, scrambler status, status/error detection, test config, and manufacturer/device identification fields.
- Dependencies/integration: standalone protocol constant header, typically used over DDC/I2C by HDMI helpers or bridge drivers.
- Risks: this is wire-protocol ABI. Scrambling and high-TMDS clock ratio bits must be programmed consistently on source and sink. Error counters use validity bits that callers must check.
- Study notes: the core operational registers are `SCDC_TMDS_CONFIG`, `SCDC_SCRAMBLER_STATUS`, and update/status flags; the rest is mainly diagnostics/identification.

## `sources/bpf-next/include/drm/display/drm_scdc_helper.h`
- Purpose: helper API for SCDC I2C access and common scrambling/high-TMDS control operations.
- Important symbols: raw `drm_scdc_read()/write()`, byte helpers, and policy helpers `drm_scdc_get_scrambling_status()`, `drm_scdc_set_scrambling()`, and `drm_scdc_set_high_tmds_clock_ratio()`.
- Dependencies/integration: depends on `i2c_adapter`, `drm_connector`, and `drm_scdc.h` register definitions.
- Risks: return types are mixed: raw accessors are `ssize_t`, higher-level setters return `bool`, so error detail is compressed in the convenience layer. Connector-based helpers imply the I2C path is discoverable from connector state elsewhere.
- Study notes: this file is the operational companion to `drm_scdc.h`; most HDMI 2.0 scrambling setup should flow through these helpers rather than open-coding register writes.

## `sources/bpf-next/include/drm/drm_accel.h`
- Purpose: core public header for the DRM “accel” minor class, including device-node constants, default fops macros, and Kconfig-gated core entry points.
- Important symbols: `ACCEL_MAJOR`, `ACCEL_MAX_MINORS`, `DRM_ACCEL_FOPS`, `DEFINE_DRM_ACCEL_FOPS()`, and exported core hooks like `accel_core_init()`, `accel_open()`, `accel_debugfs_register()`, plus `accel_minors_xa` when enabled.
- Dependencies/integration: builds on generic DRM file operations and GEM mmap. Drivers assign the generated fops to `drm_driver.fops` for accelerator-class devices.
- Risks: the fops macro bakes in specific DRM/GEM behavior; drivers with nonstandard open/mmap expectations must override carefully. Disabled-config stubs intentionally make core init succeed, so feature absence can be silent.
- Study notes: this header is mostly subsystem plumbing. The important design point is that accelerators get their own major/minor namespace but reuse standard DRM file-IO paths.
