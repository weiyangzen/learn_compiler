## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_transition.c`
- Purpose: HDCP 1.4 transition logic for both HDMI-style (`H1_*`) and DP (`D1_*`) state machines; consumes already-executed step results in `mod_hdcp_transition_input_hdcp1` and emits timers/state changes in `mod_hdcp_output`.
- Important symbols: `mod_hdcp_hdcp1_transition`, `mod_hdcp_hdcp1_dp_transition`, `current_state`, `set_state_id`, `callback_in_ms`, `set_watchdog_in_ms`, `fail_and_restart_in_ms`, `increment_stay_counter`, `set_auth_complete`; link policy flags live in `connection.link.adjust.hdcp1`.
- Integration role: this is the control-plane layer above execution/DDC/PSP helpers; it decides retry timing, repeater branching, when encryption/auth is considered complete, and when HDCP1 should be disabled or postponed.
- Risks/study notes: behavior is timing-heavy and spec-comment driven; many hard-coded delays (`300`, `500`, `1000`, `5000` ms) and DP/HDMI divergence paths make regressions likely if retry semantics or `stay_count` handling change.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_execution.c`
- Purpose: HDCP 2.x execution layer; runs the concrete operations for each state and fills `mod_hdcp_transition_input_hdcp2` with PASS/FAIL/pending outcomes.
- Important symbols: helpers like `check_hdcp2_capable`, `check_h_prime_available`, `process_rxstatus`, `known_hdcp2_capable_rx`, `locality_check`, `verify_rx_id_list_and_send_ack`, plus top-level dispatchers `mod_hdcp_hdcp2_execution` and `mod_hdcp_hdcp2_dp_execution`.
- Dependencies: uses DDC transport helpers (`mod_hdcp_read_*`, `mod_hdcp_write_*`), PSP crypto/session helpers (`mod_hdcp_hdcp2_*`), transport predicates (`is_dp_hdcp`, `is_dp_mst_hdcp`, `is_hdmi_dvi_sl_hdcp`), and kernel `msleep`.
- Integration role: separates “do the work” from transition policy; transition code later interprets these inputs to schedule retries or advance state.
- Risks/study notes: `process_rxstatus` mutates `event_ctx` (`rx_id_list_ready`) and `rx_id_list_size` as a side effect; locality check blocks with sleeps; HDMI and DP share most flow but differ in message availability semantics, so event handling bugs can be subtle.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_transition.c`
- Purpose: HDCP 2.2 policy/state-transition layer for HDMI (`H2_*`) and DP (`D2_*`) paths.
- Important symbols: `mod_hdcp_hdcp2_transition`, `mod_hdcp_hdcp2_dp_transition`; adjustment knobs `adjust->hdcp2.disable`, `force_no_stored_km`, `increase_h_prime_timeout`, `use_fw_locality_check`, `use_sw_locality_fallback`, `force_type`.
- Integration role: consumes execution results, sets watchdog/callback delays, switches between stored/no-stored KM flows, handles repeater RX ID list flow, and decides when to fall back or force restart.
- Dependencies: tightly coupled to `mod_hdcp_event_context`, `connection.is_repeater/is_km_stored`, `auth.count.stream_management_retry_count`, and helper routines from the internal HDCP framework.
- Risks/study notes: many protocol decisions are encoded as hard-coded retry windows and counters; fallback from firmware to software locality check and content stream management retries are policy-sensitive areas worth tracing first.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_ddc.c`
- Purpose: low-level HDCP message transport over HDMI I2C DDC and DP AUX/DPCD.
- Important symbols/config: `mod_hdcp_ddc_message_id`, `hdcp_i2c_offsets`, `hdcp_dpcd_addrs`, `HDCP_I2C_ADDR`, `HDCP_MAX_AUX_TRANSACTION_SIZE`, shared `read`/`write` helpers, and per-message wrappers such as `mod_hdcp_read_ake_cert`, `mod_hdcp_write_eks`, `mod_hdcp_write_poll_read_lc_fw`.
- Dependencies: `mod_hdcp->config.ddc.funcs` supplies platform I2C/AUX callbacks, including atomic write-poll-read operations; message buffers are stored in `hdcp->auth.msg`.
- Integration role: this is the transport boundary used by HDCP1/HDCP2 execution code; it also handles DP-vs-HDMI wire-format differences where DP omits the message ID byte and HDMI includes full frames.
- Risks/study notes: register/offset tables are ABI-critical; AUX transfers are chunked to 16 bytes; DP receiver ID list assembly is nontrivial and worth checking carefully if repeater auth breaks.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.c`
- Purpose: HDCP logging utilities: binary message dump, DDC trace emission, and enum/state stringification.
- Important symbols: `mod_hdcp_dump_binary_message`, `mod_hdcp_log_ddc_trace`, `mod_hdcp_status_to_str`, `mod_hdcp_state_id_to_str`.
- Dependencies: relies on log macros from `hdcp_log.h` and message buffers embedded in `struct mod_hdcp`.
- Integration role: used by trace macros to print protocol payloads and make state/status diagnostics human-readable.
- Risks/study notes: `mod_hdcp_dump_binary_message` writes only if the destination buffer is large enough and otherwise silently leaves it unchanged; state-to-string tables must be kept synchronized with enum growth.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.h`
- Purpose: macro layer for HDCP logging and trace formatting.
- Important symbols/config: `HDCP_LOG_ERR/VER/FSM/TOP/DDC`, `HDCP_ERROR_TRACE`, `HDCP_NEXT_STATE_TRACE`, `HDCP_DDC_READ_TRACE`, `HDCP_DDC_WRITE_TRACE`, `HDCP_AUTH_COMPLETE_TRACE`; most route to `DRM_DEBUG_KMS` or `pr_debug`.
- Integration role: centralizes logging format across HDCP FSM, topology, DDC, and auth-complete paths.
- Dependencies: expects `mod_hdcp_status_to_str`, `mod_hdcp_state_id_to_str`, `mod_hdcp_dump_binary_message`, and a valid `hdcp->buf`.
- Risks/study notes: DDC trace macros reuse `hdcp->buf` as a scratch formatter buffer, so logging is stateful; `HDCP_LOG_TRA` is a no-op, suggesting trace infrastructure is partly stubbed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.c`
- Purpose: bridge between the display driver’s HDCP module and AMD PSP trusted applications for topology management, session lifecycle, and HDCP cryptographic message preparation/validation.
- Important symbols: topology helpers `add/remove_display_to/from_topology_v2/v3`; HDCP1 entry points `mod_hdcp_hdcp1_*`; HDCP2 entry points `mod_hdcp_hdcp2_*`; internal `hdcp2_message_init` prepares shared-memory message descriptors.
- Dependencies: `struct psp_context`, TA shared-memory structs from `hdcp_psp.h`, `psp_hdcp_invoke`, `psp_dtm_invoke`, mutex-protected PSP contexts, and live display/link metadata from `mod_hdcp`.
- Integration role: this is the secure-world boundary; execution code calls here to create sessions, validate receiver certs/H'/L'/receiver ID lists, generate outgoing protocol frames, and enable stream encryption.
- Risks/study notes: firmware ABI and shared-buffer layout are critical; nearly every function mutates shared PSP memory under mutex and copies fixed-size blobs, so size mismatches or unsynchronized ABI changes would be high-impact.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.h`
- Purpose: defines the firmware-facing ABI for PSP DTM and HDCP trusted applications.
- Important symbols/config: command enums `ta_dtm_command`, `ta_hdcp_command`; message IDs/sizes `ta_hdcp2_msg_id`, `ta_hdcp2_hdcp2_msg_id_max_size`; shared-memory layouts `ta_dtm_shared_memory`, `ta_hdcp_shared_memory`; size constants like `PSP_HDCP_SRM_FIRST_GEN_MAX_SIZE`.
- Dependencies: includes PSP/amdgpu types (`psp_context`, `amdgpu_firmware_info`, `psp_gfx_cmd_resp`) and is consumed directly by `hdcp_psp.c`.
- Integration role: acts as the contract between kernel-side driver code and secure firmware; all prepare/process messages and topology updates are serialized through these structs.
- Risks/study notes: this is ABI-sensitive code, not ordinary internal API; field ordering, enum values, and max-size constants must stay aligned with firmware expectations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_freesync.h`
- Purpose: public interface for the FreeSync/VRR module.
- Important symbols: `mod_freesync_config`, `mod_vrr_params`, nested `mod_vrr_params_btr`, `mod_vrr_params_fixed_refresh`, `mod_vrr_params_flip_interval`, and API functions such as `mod_freesync_build_vrr_infopacket` and `mod_freesync_build_vrr_params`.
- Dependencies: uses shared display-core types from `mod_shared.h`, `dc_stream_state`, `dc_plane_state`, and `dc_info_packet`.
- Integration role: defines how display code passes capability/configuration into the VRR logic and receives packet/timing adjustments back.
- Risks/study notes: header is interface-only here; `mod_freesync` and `mod_freesync_caps` are thin/legacy-looking, with an explicit TODO that old caps references should be removed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_hdcp.h`
- Purpose: top-level public interface and common data model for the HDCP module.
- Important symbols/config: large `MOD_HDCP_STATUS_LIST`, per-link/per-display structs, DDC callback table `mod_hdcp_ddc_funcs`, PSP/DDC config `mod_hdcp_config`, policy bitfields in `mod_hdcp_link_adjustment_hdcp1/hdcp2`, event/output types, and the exported control API (`mod_hdcp_setup`, `mod_hdcp_add_display`, `mod_hdcp_process_event`, etc.).
- Dependencies: includes `os_types.h` and `signal_types.h`; downstream implementation files depend on this for structure layout and status taxonomy.
- Integration role: this is the contract between the HDCP module and the rest of DM/DC, including timers, transport hooks, display enumeration, and policy overrides.
- Risks/study notes: the status list is the canonical error vocabulary and must stay in sync with log helpers; bitfields and fixed limits (`MAX_NUM_OF_DISPLAYS`, `MAX_NUM_OF_ATTEMPTS`) encode policy, not just storage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_info_packet.h`
- Purpose: public API for building DP/HDMI info packets and adaptive-sync packets.
- Important symbols: `set_vsc_packet_colorimetry_data`, `mod_build_vsc_infopacket`, `mod_build_hf_vsif_infopacket`, adaptive-sync enums/types (`adaptive_sync_type`, `adaptive_sync_sdp_version`, `AS_Df_params`), and adaptive-sync packet builders.
- Dependencies: includes `dm_services.h` and `mod_shared.h`; forward-declares `dc_stream_state`, `dc_info_packet`, `mod_vrr_params`.
- Integration role: provides a narrow, reusable builder interface consumed by display programming paths.
- Risks/study notes: mostly interface-only; semantics depend on spec encoding in the `.c` implementation rather than being obvious from the prototypes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_shared.h`
- Purpose: small cross-module shared enums and structs for color transfer, VRR packet type, and LUT3D configuration.
- Important symbols: `color_transfer_func`, `vrr_packet_type`, `lut3d_control_flags`, `lut3d_settings`, and related gamut/rotation enums.
- Integration role: common type vocabulary used by FreeSync/info-packet and color-management related code.
- Risks/study notes: `lut3d_control_flags` is a bitfield union, so callers implicitly depend on compiler bitfield layout within the kernel build model.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_stats.h`
- Purpose: public interface for a display statistics module.
- Important symbols: opaque-ish `mod_stats`, init structs `mod_stats_caps` and `mod_stats_init_params`, and update hooks like `mod_stats_update_event`, `mod_stats_update_flip`, `mod_stats_update_vupdate`, `mod_stats_update_freesync`.
- Dependencies: includes `dm_services.h`.
- Integration role: exposes a simple stats/event recording API to other display components.
- Risks/study notes: only declarations are visible; implementation details, storage costs, and threading assumptions are outside this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_vmid.h`
- Purpose: interface for VMID allocation/reset logic in the display stack.
- Important symbols: `MAX_VMID`, opaque `mod_vmid`, `mod_vmid_get_for_ptb`, `mod_vmid_reset`, `mod_vmid_create`, `mod_vmid_destroy`.
- Dependencies: includes `dc.h` and references `dc_virtual_addr_space_config`.
- Integration role: lets display code map page-table bases to VMIDs without exposing implementation.
- Risks/study notes: header-only in this subset; `MAX_VMID 16` is a hard architectural limit exposed at API level.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/info_packet/Makefile`
- Purpose: build integration for the `info_packet` submodule.
- Important symbols/config: `INFO_PACKET = info_packet.o`, `AMD_DAL_INFO_PACKET`, and appending to `AMD_DISPLAY_FILES`.
- Integration role: ensures the single implementation object is compiled into the AMD display build.
- Risks/study notes: minimal logic; object list changes here directly affect linkage of the public `mod_info_packet` APIs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/info_packet/info_packet.c`
- Purpose: implements VSC SDP, HDMI HF-VSIF, and adaptive-sync info-packet construction.
- Important symbols/config: VSC revision enum `vsc_packet_revision`; packet field masks/constants for VTEM and colorimetry; main builders `set_vsc_packet_colorimetry_data`, `mod_build_vsc_infopacket`, `mod_build_hf_vsif_infopacket`, `mod_build_adaptive_sync_infopacket[_v1/_v2]`.
- Dependencies: deep use of `dc_stream_state` timing/link fields, color-space enums, 3D timing/view format enums, and `dc_info_packet`.
- Integration role: translates stream/link capabilities into spec-encoded packet bytes used when programming HDMI/DP link sideband packets.
- Risks/study notes: logic is spec-constant heavy and sensitive to exact byte placement; colorimetry encoding intentionally special-cases some BT.2020 + gamma paths, so packet validation should start from this file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/Makefile`
- Purpose: build integration for the `power` helper submodule.
- Important symbols/config: `MOD_POWER = power_helpers.o`, `AMD_DAL_MOD_POWER`, and `AMD_DISPLAY_FILES +=`.
- Integration role: includes power-helper functionality in the AMD display object list.
- Risks/study notes: no behavior here beyond object selection.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.c`
- Purpose: mixed power-management helper implementation covering ABM/DMCU IRAM programming, DMUB ABM config loading, PSR/PSR-SU calculations, Replay config helpers, and custom backlight profile export.
- Important symbols/config: static ABM tuning tables (`min_reduction_table*`, `abm_config`, `abm_settings*`), packed IRAM layouts `iram_table_v_2` / `iram_table_v_2_2`, loaders `dmcu_load_iram` / `dmub_init_abm_config`, PSR helpers `is_psr_su_specific_panel`, `mod_power_calc_psr_configs`, Replay helpers like `set_replay_frame_skip_number`.
- Dependencies: heavy coupling to DMCU/ABM/DC core types, DPCD caps, panel replay/PSR fields, endian conversion helpers, and ASSERT/macros from the display stack.
- Integration role: central utility layer for firmware-side backlight/power tuning and for deriving PSR/Replay parameters from timing and sink capabilities.
- Risks/study notes: this file is full of hardware/spec magic numbers and packed data tables; endianness handling differs by ABM version, and panel-specific whitelist/blacklist logic for PSR-SU is encoded inline by sink IDs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/power/power_helpers.h`
- Purpose: public declarations for the power helper routines and ABM parameter input struct.
- Important symbols: `dmcu_iram_parameters`, `dmcu_load_iram`, `dmub_init_abm_config`, Replay/PSR helpers, `fill_custom_backlight_caps`, `reset_replay_dsync_error_count`.
- Dependencies: includes DMCU/ABM/core display headers and forward-declares `resource_pool`.
- Integration role: defines the callable surface used by display power-management code around ABM, PSR, and Replay.
- Risks/study notes: header declares `change_replay_to_psr` and `change_psr_to_replay`, but implementations are not visible in this subset, so call sites should be checked elsewhere before assuming local definitions.
