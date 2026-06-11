## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dp_types.h`
- Purpose: central DisplayPort/eDP/USB4-DP tunneling type catalog for DC; it defines link rates, training patterns, DPCD bitfield mirrors, sink capabilities, tunneling bandwidth data, PSR/Replay capability records, dongle caps, trace structs, and many temporary DPCD register macros.
- Important symbols/config: `enum dc_link_rate`, `struct dc_link_settings`, `struct dc_lane_settings`, `struct dpcd_caps`, `struct dc_lttpr_caps`, `struct dc_dongle_caps`, `struct dpcd_usb4_dp_tunneling_info`, `struct dp_trace`; many `union ... { bits; raw; }` forms map raw DPCD bytes to named fields.
- Dependencies/integration/risk: depends on `os_types.h` and `dc_ddc_types.h`, and is pulled transitively into wider DC type headers; this is effectively an ABI surface between AUX/DPCD parsing and higher link-management code. Risks are heavy compiler bitfield-layout dependence, legacy/duplicate enum encodings (`LINK_RATE_*` vs `DP_TEST_LINK_RATE_*`), and temporary `#ifndef` DPCD defines that can drift from upstream DRM headers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dsc.h`
- Purpose: public DSC helper API for parsing sink DSC caps and computing encoder/bandwidth/config decisions.
- Important symbols/config: `struct dc_dsc_bw_range`, `struct display_stream_compressor`, `struct dc_dsc_policy`, `struct dc_dsc_config_options`; key entry points are `dc_dsc_parse_dsc_dpcd`, `dc_dsc_compute_bandwidth_range`, `dc_dsc_compute_config`, and policy toggles like `dc_dsc_policy_set_max_target_bpp_limit`.
- Dependencies/integration/risk: includes `dc_types.h`, so it operates on core DC timing and decoded DSC caps (`struct dsc_dec_dpcd_caps`). Integration is between DPCD capability parsing and link/timing validation. Risk is policy/config split being acknowledged as temporary in comments, so DM-owned overrides can obscure hardware-vs-policy boundaries.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.c`
- Purpose: thin forwarding layer from DC into DMCU EDID/VSDB parsing services.
- Important symbols/config: `dc_edid_parser_send_cea`, `dc_edid_parser_recv_cea_ack`, `dc_edid_parser_recv_amd_vsdb`; each fetches `dc->res_pool->dmcu`, checks `is_dmcu_initialized`, then conditionally invokes a function pointer.
- Dependencies/integration/risk: depends on `dce/dce_dmcu.h` and `dc_edid_parser.h`; integration point is firmware-assisted parsing rather than direct parser logic. Risk is intentionally minimal behavior: missing DMCU support silently returns `false`, so callers must distinguish “unsupported/unavailable” from actual parse failure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.h`
- Purpose: header for the DMCU-backed EDID parser bridge.
- Important symbols/config: declares the three exported helpers for CEA block send/ack and AMD VSDB receive; depends only on `struct dc` from `core_types.h`.
- Dependencies/integration/risk: serves as a narrow interface boundary for other DC code that wants firmware parsing help. Study note: the header exposes no parser data structures, which reinforces that the real logic lives behind DMCU callbacks.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.c`
- Purpose: builds DMUB fused I/O command sequences for HDCP-style atomic `write -> poll -> read` operations over I2C or AUX.
- Important symbols/config: `op_i2c_convert`, `op_aux_convert`, `atomic_write_poll_read`, `dm_atomic_write_poll_read_i2c`, `dm_atomic_write_poll_read_aux`; commands are packed into `union dmub_rb_cmd[3]` with `DMUB_CMD__FUSED_IO_EXECUTE`, timeout aggregation, and `ddc_line` derived from `link->ddc->ddc_pin->pin_data->en`.
- Dependencies/integration/risk: depends on `dc_fused_io.h`, `dm_helpers.h`, and `gpio.h`; it integrates HDCP atomic ops with DMUB execution via `dm_helpers_execute_fused_io`. Visible risks: readback copies from `commands[0].fused_io.request.buffer` instead of the third command buffer, and success is judged only from `commands[0]` status, so correctness depends on DMUB command-buffer semantics not shown here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.h`
- Purpose: public declarations for the fused I/O helpers.
- Important symbols/config: two exported entry points, `dm_atomic_write_poll_read_i2c` and `dm_atomic_write_poll_read_aux`, operating on `struct dc_link` plus `mod_hdcp` op descriptors.
- Dependencies/integration/risk: includes `dc.h` and `mod_hdcp.h`, so it is meant for higher-level link/HDCP orchestration. Study note: the interface is intentionally specialized rather than general DMUB command submission.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hdmi_types.h`
- Purpose: HDMI/dual-mode adaptor/SCDC register and bitfield definitions used by DC.
- Important symbols/config: adaptor constants like `DP_ADAPTOR_TYPE2_*`, `DP_HDMI_DONGLE_ADDRESS`, SCDC register offsets like `HDMI_SCDC_TMDS_CONFIG`, and raw byte decoders such as `union hdmi_scdc_update_read_data`, `union hdmi_scdc_ced_data`, `union hdmi_scdc_manufacturer_OUI_data`.
- Dependencies/integration/risk: depends only on `os_types.h`, then gets included through `dc_types.h`; it supports dongle detection and HDMI 2.0 SCDC status/control handling. Risk is the same bitfield/raw-layout sensitivity seen in DP types.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_helper.c`
- Purpose: generic low-level register helper implementation for direct MMIO and DMUB-offloaded register sequences.
- Important symbols/config: `generic_reg_update_ex`, `generic_reg_set_ex`, `generic_reg_get{,2..8}`, `generic_reg_wait`, indirect register helpers, and gather/execute APIs `reg_sequence_start_gather`, `reg_sequence_start_execute`, `reg_sequence_wait_done`; DMUB paths use `struct dc_reg_helper_state` command packing for read-modify-write, burst-write, and reg-wait commands.
- Dependencies/integration/risk: depends on Linux delay APIs, `dm_services.h`, `dc_dmub_srv.h`, and `reg_helper.h`; this is a core plumbing layer under register macros used across the display stack. Visible risks: return values change meaning under offload mode (`generic_reg_set_ex` can return a packed-boolean success value, not a register value), and correctness depends on callers not relying on synchronous readback while `gather_in_progress` is active.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_hw_types.h`
- Purpose: hardware-facing type universe for planes, surfaces, tiling, timing, cursor, color/gamma, writeback, histogram, and DSC programming.
- Important symbols/config: `struct dc_plane_address`, `struct dc_flip_addrs`, `struct dc_tiling_info`, `struct dc_crtc_timing`, `struct dc_dsc_config`, `struct dc_cursor_attributes`, `enum surface_pixel_format`, `enum dc_color_space`, `enum dc_pixel_encoding`; many of these are direct inputs to HW sequencer programming.
- Dependencies/integration/risk: includes `os_types.h`, `fixed31_32.h`, `signal_types.h`; it is one of the most reused headers in DC and feeds both state objects and hardware block programming. Risk is very high coupling and convention-heavy fields where unit/encoding mismatches would be hard to detect.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_plane.h`
- Purpose: public plane-state lifecycle and query interface.
- Important symbols/config: `dc_create_plane_state`, `dc_plane_get_status`, retain/release helpers, `dc_plane_force_dcc_and_tiling_disable`, and `dc_plane_copy_config`; `union dc_plane_status_update_flags` lets callers request selective status refresh.
- Dependencies/integration/risk: depends on `dc_hw_types.h`; integrates plane objects into the larger `dc_state` and stream update flow. Study note: the API suggests refcounted, copyable plane objects with status lazily refreshed by flags.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_plane_priv.h`
- Purpose: private plane helpers for construction/destruction and state-to-pipe mapping.
- Important symbols/config: `dc_plane_construct`, `dc_plane_destruct`, `dc_plane_get_pipe_mask`.
- Dependencies/integration/risk: includes `dc_plane.h` and exposes internals needed by core state/resource code, not external clients. Study note: `get_pipe_mask` hints each plane may span multiple pipes after resource assignment.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.c`
- Purpose: translates between DC pipe/plane/stream structures and the separate SPL scaler library’s input/output structs.
- Important symbols/config: callback tables `dcn2_spl_callbacks`/`dcn32_spl_callbacks`/`dcn401_spl_callbacks`; `translate_SPL_in_params_from_pipe_ctx` populates SPL rectangles, taps, rotation, ODM/MPC slice info, debug overrides, EASF/sharpness/LLS/cositing/TF preferences; `translate_SPL_out_params_to_pipe_ctx` writes scaler program output back into `pipe_ctx->plane_res.scl_data`.
- Dependencies/integration/risk: depends on `dc_spl_translate.h` and DCN-specific DPP headers for line-buffer partition calculators; it is the adapter layer between DC core state and SPL. Visible risk: tap translation is asymmetric (`populate_taps_from_spltaps` adds 1 back), so the code relies on an undocumented SPL “stored minus one” convention.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_spl_translate.h`
- Purpose: exported translator declarations for SPL/DC interoperability.
- Important symbols/config: `translate_SPL_in_params_from_pipe_ctx` and `translate_SPL_out_params_to_pipe_ctx`.
- Dependencies/integration/risk: includes `dc.h`, `resource.h`, `dm_helpers.h`; integration role is explicit adapter glue rather than business logic. Study note: callers need `pipe_ctx`, so this sits after resource assignment, not before validation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stat.h`
- Purpose: lock-light DC statistics/DMUB notification interface.
- Important symbols/config: `dc_stat_get_dmub_notification` and `dc_stat_get_dmub_dataout`; comment explicitly says these run without DAL/DC locks.
- Dependencies/integration/risk: depends on `dc.h` and `dmub/dmub_srv.h`; it is a narrow read-only path for external status polling. Risk is concurrency sensitivity: only specially designated variables are safe to touch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_state.h`
- Purpose: public lifecycle and mutation API for `struct dc_state`, the aggregate display configuration object.
- Important symbols/config: create/copy/retain/release functions plus stream/plane mutators like `dc_state_add_stream`, `dc_state_remove_stream`, `dc_state_add_plane`, `dc_state_remove_plane`, and `dc_state_get_stream_status`.
- Dependencies/integration/risk: includes `inc/core_status.h`; this is the top-level object used for validation, composition, and commit staging. Risk is ownership complexity because state, streams, and planes are all separately refcounted objects.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_state_priv.h`
- Purpose: private state helpers for SubVP/phantom stream management and stream lookup.
- Important symbols/config: `dc_state_get_stream_from_id`, `dc_state_get_pipe_subvp_type`, pairing helpers, phantom create/add/remove/release APIs, and cursor/SubVP limit helpers such as `dc_state_set_stream_subvp_cursor_limit`.
- Dependencies/integration/risk: depends on `dc_state.h` and `dc_stream.h`; it extends core state management with advanced resource virtualization. Risk is high because phantom/main stream pairing and cursor-limit flags create non-obvious invariants outside the public state API.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream.h`
- Purpose: main public stream-state API and structure definition for mode timing, infoframes, VRR/PSR-related settings, writeback, cursor state, and update flows.
- Important symbols/config: `struct dc_stream_state`, `struct dc_stream_status`, `struct dc_stream_update`, scratch-space update pipeline (`dc_update_planes_and_stream_*`), writeback/DSC helpers, cursor APIs, dynamic metadata APIs, and many info packet fields (`vrr_infopacket`, `avi_infopacket`, etc.).
- Dependencies/integration/risk: includes `dc_types.h` and `grph_object_defs.h`; this is the central object linking sink/link/timing/plane composition to commit-time programming. Risks are update complexity and many optional pointer fields in `dc_stream_update`, which make partial-update correctness entirely caller-driven.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stream_priv.h`
- Purpose: private stream helpers for construction/IDs and panel luminance-based flicker calculations.
- Important symbols/config: `dc_stream_construct`, `dc_stream_destruct`, `dc_stream_assign_stream_id`, and several `dc_stream_calculate_*flickerless*` helpers operating on refresh-rate/luminance constraints.
- Dependencies/integration/risk: includes `dc_stream.h`; these helpers support internal stream initialization plus panel-behavior policy. Study note: flicker logic is separated into private helpers, implying higher-level VRR/Replay code consults them indirectly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_trace.h`
- Purpose: tracepoint convenience macros for DC pipe/clock/FPU/OPTC events.
- Important symbols/config: `TRACE_DC_PIPE_STATE`, `TRACE_DCE_CLOCK_STATE`, `TRACE_DCN_CLOCK_STATE`, `TRACE_DCN_FPU`, `TRACE_OPTC_LOCK_UNLOCK_STATE`; all wrap tracepoints from `amdgpu_dm_trace.h`.
- Dependencies/integration/risk: macro-only header, integrated into debug/instrumentation call sites. Risk is macro opacity: `TRACE_DC_PIPE_STATE` creates its own loop variable and local `pipe_ctx`, so call-site scoping/debugging can be harder.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_types.h`
- Purpose: umbrella DC type header that aggregates lower-level type headers and defines most shared runtime/state/config structures.
- Important symbols/config: `struct dc_context`, `struct dc_edid_caps`, `struct dsc_dec_dpcd_caps`, `struct psr_settings`, `struct replay_settings`, `struct dc_panel_config`, `enum dc_link_encoding_format`, `enum mall_stream_type`, and many enums/structs for EDID, audio, power, PSR, Replay, LUT memory, validation, and tunnel bandwidth.
- Dependencies/integration/risk: includes nearly every foundational type header (`dc_dp_types.h`, `dc_hdmi_types.h`, `dc_hw_types.h`, etc.), making it a high-fanout dependency nexus. Risks are compile coupling, layered-abstraction leakage, and many bitfield-heavy structs that effectively behave like internal ABI contracts.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/Makefile`
- Purpose: build manifest for the DCCG subcomponent, conditionally adding per-ASIC source objects when `CONFIG_DRM_AMD_DC_FP` is enabled.
- Important symbols/config: per-generation variables like `DCCG_DCN20`, `DCCG_DCN21`, `DCCG_DCN401`, `DCCG_DCN42`, assembled into `AMD_DISPLAY_FILES` via `$(AMDDALPATH)/dc/dccg/...`.
- Dependencies/integration/risk: integrates the right DCCG implementation files into the broader AMD DAL build. Study note: manifest order mirrors ASIC version growth and shows no object for some headers-only variants.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.c`
- Purpose: base DCN2.0 Display Clock Control Generator implementation.
- Important symbols/config: `dccg2_update_dpp_dto`, `dccg2_get_dccg_ref_freq`, `dccg2_set_fifo_errdet_ovr_en`, `dccg2_otg_add_pixel`, `dccg2_otg_drop_pixel`, `dccg2_init`, `dccg2_allow_clock_gating`, `dccg2_enable_memory_low_power`, plus factory/destructor `dccg2_create` and `dcn_dccg_destroy`.
- Dependencies/integration/risk: depends on register helper macros and `dcn20_dccg.h`; it programs DTO ratios, reference-clock control, pixel add/drop, and a few hardcoded init values. Risks are hardware-magic constants in `dccg2_init` and the assumption that non-xtalin refclock sources are invalid/unobservable.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.h`
- Purpose: DCN2.x DCCG register-schema header defining register lists, field-list macros, register/mask structs, and creation prototypes.
- Important symbols/config: `DCCG_REG_LIST_DCN2`, `DCCG_MASK_SH_LIST_DCN2`, `DCCG_REG_FIELD_LIST`, `struct dccg_shift`, `struct dccg_mask`, `struct dccg_registers`, `struct dcn_dccg`.
- Dependencies/integration/risk: includes `dccg.h` and feeds code-generation-style register plumbing used by all later DCCG variants. Risk is extreme macro density: small field-list mistakes would corrupt many ASIC mappings at compile time with limited local clarity.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.c`
- Purpose: DCN2.01 DCCG variant with mostly shared behavior and a VBIOS-owned DPP DTO path.
- Important symbols/config: `dccg201_update_dpp_dto` is intentionally empty (“vbios handles it”); all other function pointers reuse `dccg2_*`, and `dccg201_create` mirrors the base allocator/wiring pattern.
- Dependencies/integration/risk: depends on `dcn201_dccg.h` plus `dcn20/dcn20_dccg.h`; integration is by specialization-through-function-table, not code duplication. Study note: the single no-op override is the meaningful behavioral delta.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.h`
- Purpose: declaration header for the DCN2.01 DCCG factory.
- Important symbols/config: includes `dcn20/dcn20_dccg.h` and declares `dccg201_create`.
- Dependencies/integration/risk: pure specialization header; all register/type machinery is inherited from DCN2.0. Study note: no extra register-list macros means this ASIC reuses the base register schema.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.c`
- Purpose: DCN2.1 DCCG variant with different DPP DTO programming and S0i3-specific init handling.
- Important symbols/config: `dccg21_update_dpp_dto` programs `phase = ceil(req/10MHz)` and `modulo = trunc(ref/10MHz)`, enabling DTO even for unused pipes; `dccg21_init` skips `dccg2_init` when `dccg2_is_s0i3_golden_init_wa_done` detects the BIOS marker.
- Dependencies/integration/risk: depends on `dcn20_dccg.h` and `dcn21_dccg.h`; integration role is adapting clock programming to firmware and low-power resume behavior. Risk is heavy dependence on comments/hardware convention for the S0i3 marker value in `MICROSECOND_TIME_BASE_DIV`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.h`
- Purpose: declaration header for the DCN2.1 DCCG factory.
- Important symbols/config: declares `dccg21_create`.
- Dependencies/integration/risk: minimal header with no extra schema macros, so most implementation detail lives in the `.c` and inherited DCN2 headers. Study note: the real specialization is behavioral, not structural.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.c`
- Purpose: DCN3.0/3 generic DCCG factory layer reusing DCN2 behavior.
- Important symbols/config: `dccg3_funcs` is effectively the DCN2 function table reused unchanged; both `dccg3_create` and `dccg30_create` allocate the same `struct dcn_dccg` and bind identical funcs.
- Dependencies/integration/risk: depends on `dcn30_dccg.h`; integration role is mostly naming/instantiation for newer register maps. Study note: visible behavior change is absent here, so DCN3 differences mostly live in register schemas or later versions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn30/dcn30_dccg.h`
- Purpose: DCN3.0 register-list/mask extension header on top of the DCN2 base.
- Important symbols/config: `DCCG_REG_LIST_DCN30` adds `HDMICHARCLK` and `PHY*SYMCLK` clock-control registers; `DCCG_MASK_SH_LIST_DCN3` adds associated field mappings; declares `dccg3_create` and `dccg30_create`.
- Dependencies/integration/risk: includes `dcn20/dcn20_dccg.h`; it bridges newer clock domains into the shared DCCG plumbing. Risk is register-schema drift across generations hidden behind similarly named macros.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.c`
- Purpose: DCN3.01 DCCG factory variant.
- Important symbols/config: `dccg301_funcs` again reuses `dccg2_*` behavior wholesale; `dccg301_create` follows the standard allocator/init pattern.
- Dependencies/integration/risk: depends on `dcn301_dccg.h`; integration is another ASIC-specific binding layer. Study note: the behavior is generic, so the corresponding header’s trimmed register list is the notable specialization.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.h`
- Purpose: DCN3.01-specific register-list/mask definition header.
- Important symbols/config: `DCCG_REG_LIST_DCN301` exposes only four `DPPCLK_DTO_PARAM` instances plus shared control regs; `DCCG_MASK_SH_LIST_DCN301` maps just the needed DTO/refclk fields; declares `dccg301_create`.
- Dependencies/integration/risk: includes `dcn20/dcn20_dccg.h`; it represents a reduced-resource ASIC variant. Study note: compared with `dcn30_dccg.h`, this header makes the hardware downsizing explicit.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn302/dcn302_dccg.h`
- Purpose: header-only register-schema specialization for DCN3.02.
- Important symbols/config: `DCCG_REG_LIST_DCN3_02` uses the common DCN base plus a fifth `DPPCLK` DTO register, and `DCCG_MASK_SH_LIST_DCN3_02` maps the matching enable/DB fields.
- Dependencies/integration/risk: includes `dcn30/dcn30_dccg.h`; there is no local implementation file in this work item, so this header is likely consumed by another shared DCCG implementation. Study note: it encodes “5 DPPs, otherwise common base” succinctly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h`
- Purpose: header-only register-schema specialization for DCN3.03.
- Important symbols/config: `DCCG_REG_LIST_DCN3_03` reduces the block to two `DPPCLK_DTO_PARAM`s, two OTGs, and a few common control registers; `DCCG_MASK_SH_LIST_DCN3_03` provides the corresponding field mappings.
- Dependencies/integration/risk: includes `dcn30/dcn30_dccg.h`; like `dcn302_dccg.h`, it supplies generation-specific register metadata to shared DCCG code. Study note: the compact register set strongly suggests a smaller display pipeline count for this ASIC subset.
