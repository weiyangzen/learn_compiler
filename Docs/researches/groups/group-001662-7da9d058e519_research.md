## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.c`
- Purpose: core i915 HDCP controller for both HDCP 1.4 and 2.2 across HDMI, DP, and DP MST. It owns capability detection, authentication, encryption enable/disable, link integrity polling, connector property state, debugfs hooks, and firmware-component binding.
- Important symbols/configuration: `USE_HDCP_GSC()` selects GSC-backed HDCP2 on display version >= 14; `KEY_LOAD_TRIES` and `HDCP2_LC_RETRY_CNT` bound retry behavior; `_intel_hdcp_enable()`, `intel_hdcp1_enable()`, `_intel_hdcp2_enable()`, `intel_hdcp_disable()`, `intel_hdcp_check_link()`, and `intel_hdcp2_check_link()` are the main lifecycle paths. DP MST stream handling is built around `intel_hdcp_prepare_streams()`, `intel_hdcp_required_content_stream()`, `hdcp->seq_num_m`, `hdcp->seq_num_v`, and `dig_port->hdcp.port_data`.
- Dependencies: hardware MMIO/register helpers (`intel_de_*`, `intel_hdcp_regs.h`), DRM HDCP helpers/revocation checks, display power/runtime PM, MST topology state, bus-specific callbacks via `struct intel_hdcp_shim`, and HDCP2 firmware services via `struct i915_hdcp_arbiter` or GSC wrappers.
- Integration role: sits between connector atomic state/UAPI content protection property and transport-specific implementations. HDMI/DP code supply the shim; firmware or GSC supply HDCP2 cryptographic/session operations; periodic workqueues and CP_IRQ feed reauthentication/topology handling.
- Risks and study notes: heavy lock/workqueue interaction (`hdcp->mutex`, `dig_port->hdcp.mutex`, `display->hdcp.hdcp_mutex`) makes ordering important; MST shares auth state and stream counters across connectors on one port; HDCP1 SHA-1/V' validation code is register-layout sensitive and easy to regress; fallback policy prefers HDCP2.2 unless forced or content type forbids HDCP1.4 fallback; cleanup deliberately avoids canceling `prop_work` under connection mutex assumptions.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.h`
- Purpose: public interface for the display-side HDCP subsystem.
- Important symbols/configuration: `HDCP_ENCRYPT_STATUS_CHANGE_TIMEOUT_MS` centralizes short hardware transition waits; exported entry points cover atomic check, init/cleanup, enable/disable, pipe updates, CP_IRQ handling, component lifecycle, capability query, and debugfs/info reporting.
- Dependencies: forward-declares DRM connector/state, Intel display/encoder/port structures, and `enum port`; implementation lives in `intel_hdcp.c`.
- Integration role: included by connector/encoder code such as HDMI/DP paths to wire HDCP into atomic modeset and hotplug/link maintenance flows.
- Risks and study notes: interface is intentionally narrow; behavior details such as HDCP2 fallback policy and worker scheduling are not visible here and must be read in `intel_hdcp.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.c`
- Purpose: implements the HDCP2 arbiter operations using GSC firmware message exchange instead of the MEI component path.
- Important symbols/configuration: each helper builds a `wired_cmd_*` request/response pair, fills generic header fields (`api_version`, `command_id`, `buffer_len`), copies `hdcp_port_data` addressing (`port_type`, `hdcp_ddi`, `hdcp_transcoder`, `protocol`), and calls `intel_parent_hdcp_gsc_msg_send()`. The `gsc_hdcp_ops` table provides session init, cert verification, locality check, session key generation, repeater validation, stream auth, enable auth, and close session.
- Dependencies: `drm/intel/i915_hdcp_interface.h` for firmware ABI structs/constants, `intel_parent.h` for GSC transport/context allocation, and `display->hdcp.gsc_context` / `display->hdcp.arbiter` storage managed under `display->hdcp.hdcp_mutex`.
- Integration role: `intel_hdcp_gsc_init()` allocates an `i915_hdcp_arbiter`, attaches `gsc_hdcp_ops`, and makes HDCP2 flows in `intel_hdcp.c` use GSC transparently on newer platforms; `intel_hdcp_gsc_fini()` tears that path down.
- Risks and study notes: this code is ABI-sensitive to firmware struct sizes and field packing; most failures collapse to `-EIO` on non-success status, so debugging depends on firmware status logging; `intel_hdcp_gsc_verify_mprime()` dynamically sizes a variable-length request from `data->k`, making stream-count correctness critical.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.h`
- Purpose: minimal declaration header for the GSC-backed HDCP2 initialization/teardown entry points.
- Important symbols/configuration: `intel_hdcp_gsc_init()` and `intel_hdcp_gsc_fini()`.
- Dependencies: only forward-declares `struct intel_display`; concrete behavior is in `intel_hdcp_gsc_message.c`.
- Integration role: lets `intel_hdcp.c` switch component setup between GSC and classic typed component binding.
- Risks and study notes: no ABI details are exposed here; callers must still gate usage with platform checks such as `USE_HDCP_GSC()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_regs.h`
- Purpose: register map and bit definitions for i915 HDCP 1.4/2.2 hardware blocks.
- Important symbols/configuration: `TRANS_HDCP()` chooses transcoder-based vs port-based addressing on display version >= 12; macros like `HDCP_CONF()`, `HDCP_STATUS()`, `HDCP2_CTL()`, `HDCP2_STATUS()`, `HDCP_REP_CTL`, and `HDCP_SHA_V_PRIME()` abstract generation-specific MMIO layout. Bitfields define key load triggers/status, repeater/SHA controls, auth/encryption state, and HDCP2 link/stream status.
- Dependencies: `intel_display_reg_defs.h` MMIO helpers/macros such as `_MMIO`, `_MMIO_TRANS`, `_PICK`, `REG_BIT`, and `REG_GENMASK`.
- Integration role: consumed directly by `intel_hdcp.c` and HDMI/DP transport code for authentication sequencing, encryption enablement, repeater hashing, and integrity checks.
- Risks and study notes: several registers are reused across generations with different addressing rules; comments note spec ambiguity (`HDCP_DDIE_SHA1_M0 /* Bspec says 5? */`), so hardware docs matter; mistakes here would silently break crypto flow despite compiling cleanly.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_shim.h`
- Purpose: defines the transport-adaptation vtable between generic HDCP logic and bus-specific receiver access rules.
- Important symbols/configuration: `enum check_link_response` distinguishes protected/topology-change/integrity-failure/reauth; `struct intel_hdcp_shim` contains HDCP1 receiver I/O hooks, signalling toggles, MST stream-encryption hooks, HDCP2 message read/write hooks, stream type configuration, 2.2 link checks, and optional remote capability query. `protocol` records the wired protocol for firmware APIs.
- Dependencies: includes `drm/intel/i915_hdcp_interface.h` for HDCP2 protocol types and message structures; referenced heavily from `intel_hdcp.c`.
- Integration role: HDMI and DP implementations instantiate one shim each so the core code can stay transport-agnostic while still handling DDC vs AUX differences, register naming differences, and MST stream encryption specifics.
- Risks and study notes: many callbacks are optional and the core branches on presence; incorrect shim semantics can produce failures that look like generic auth problems; the large comment block is useful orientation for why receiver access differs across HDMI and DP.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.c`
- Purpose: main HDMI connector/encoder implementation for i915. Visible code spans infoframe programming across generations, HDMI mode validation/configuration, HDMI/dual-mode EDID detection, scrambling/audio/colorspace decisions, DSC helper math, connector registration, and the HDMI-side HDCP shim.
- Important symbols/configuration: generation-specific infoframe backends (`g4x_*`, `ibx_*`, `cpt_*`, `vlv_*`, `hsw_*`) are selected by `intel_infoframe_init()`. HDMI state computation centers on `intel_hdmi_compute_config()`, which derives sink/output format, BPC, TMDS clock, scrambling, audio, VRR, and AVI/SPD/vendor/DRM/GCP infoframes. The local `intel_hdmi_hdcp_shim` wires HDMI DDC-based HDCP 1.4/2.2 access into `intel_hdcp.c`.
- Dependencies: DRM HDMI/EDID/SCDC helpers, CEC notifier, GMBUS/I2C, display register accessors, platform capability helpers, audio/link-bandwidth/pfit/VRR modules, and HDCP register/core headers.
- Integration role: this file is the HDMI transport endpoint for the display stack. It creates the connector, attaches properties, computes atomic mode state, programs HDMI packets, manages EDID/hotplug state, and invokes `intel_hdcp_init()` when HDCP is supported.
- HDCP-specific notes: `intel_hdmi_hdcp_read()/write()` provide DDC register transactions; HDCP1 callbacks cover An/Aksv, BKSV, BSTATUS, repeater/KSV/V' access, signalling toggles, and Ri' link checks; HDCP2 callbacks implement message polling via RXSTATUS, message read/write windows, capability detection, and 2.2 link-status interpretation.
- Risks and study notes: the file mixes broad HDMI pipeline logic with HDCP transport code, so call-path boundaries matter; platform-specific DDC pin selection and TMDS clock holes are easy sources of mode failures; infoframe programming depends on per-generation register quirks and write ordering; HDCP2 HDMI message timing is spec-driven via `get_hdcp2_msg_timeout()` and may be fragile around sink behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.h`
- Purpose: public declarations for HDMI connector setup, mode computation, infoframe helpers, scrambling, BPC/TMDS/DSC helpers, and a few generation-specific infoframe functions.
- Important symbols/configuration: exports `intel_hdmi_init_connector()`, `intel_hdmi_compute_config()`, `intel_hdmi_compute_has_hdmi_sink()`, `intel_hdmi_handle_sink_scrambling()`, `intel_hdmi_tmds_clock()`, DSC sizing helpers, infoframe accessors, and `intel_hdmi_is_frl()`.
- Dependencies: forward-declares DRM and i915 display structures plus HDMI infoframe/output format enums.
- Integration role: consumed by other display modules that need HDMI capability checks, config derivation, or hardware state reads without pulling in the full implementation.
- Risks and study notes: header exposes utility functions with policy embedded in the `.c` file, especially around DSC, scrambling, and sink-format selection; understanding behavior still requires reading `intel_hdmi.c`.
