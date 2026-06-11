## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.c`
- Purpose/integration: DCN401 stream encoder implementation for DVI/HDMI/DP; wires hardware register programming into `stream_encoder_funcs`, then `dcn401_dio_stream_encoder_construct()` installs that vtable for the display pipeline.
- Key symbols/deps: `enc401_stream_encoder_*` handle HDMI/DVI setup, DP unblank, DP MSA/pixel-format programming, FE enable, metadata, FIFO/input-mode, and stream-to-link mapping; depends on `dcn10_stream_encoder`, BIOS `encoder_control`, `reg_helper` macros, `link_service`, AFMT/VPG hooks, and reused helpers from DCN30/32/35.
- Risks/study notes: much behavior is register-order sensitive (`DP_VID_*`, steer FIFO, `DIG_FIFO_*`, metadata packet lines); several comments mention removed/implicit registers and TODOs, so compare against prior gens when debugging timing, DSC, HDMI scramble, or audio packet regressions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.h`
- Purpose/integration: declaration surface for the DCN401 stream encoder plus the register-field mask/shift list macro used by ASIC-specific register tables.
- Key symbols/deps: `SE_COMMON_MASK_SH_LIST_DCN401(mask_sh)` enumerates every field touched by the `.c` file, including DP pixel format/MSA, HDMI packets, metadata, FE/FIFO, and stream mapper; prototypes expose constructor and the exported helpers used by later generations.
- Risks/study notes: this header is ABI-like glue between generated register definitions and runtime code; missing fields here will silently break `REG_UPDATE/GET` callsites, so keep it in sync with any added register accesses.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.c`
- Purpose/integration: DCN42 link encoder specialization; mostly reuses DCN35/DCN32/DCN401 behavior but adds HPD sense/filter helpers and a constructor that populates feature flags from VBIOS.
- Key symbols/deps: `dcn42_get_hpd_state()`, `dcn42_program_hpd_filter()`, `dcn42_link_encoder_construct()`; depends on `dcn10_link_encoder`/`dcn20_link_encoder`, BIOS `get_connector_speed_cap_info`, HPD register macros, and inherited function implementations like `dcn35_link_encoder_enable_dp_output`.
- Risks/study notes: constructor hardcodes capability defaults then overrides from BIOS and debug flags; wrong VBIOS data, connector classification, or transmitter-to-engine mapping will misreport DP2/UHBR/HDMI support.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_link_encoder.h`
- Purpose/integration: DCN42 link encoder declarations and the mask/shift list for BE/DP/AUX/HPD/DIO clock control registers consumed by the implementation and shared helpers.
- Key symbols/deps: `LINK_ENCODER_MASK_SH_LIST_DCN42(mask_sh)` includes DIG BE control, DP training/FEC/MST fields, AUX timing, HPD toggles, and DIO clock gating; prototypes export constructor and HPD operations.
- Risks/study notes: like other mask headers, this is register-contract metadata; if a shared helper starts touching a field not listed here, compilation may still succeed elsewhere but runtime register macros for DCN42 will be incomplete.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.c`
- Purpose/integration: DCN42 stream encoder specialization; reuses DCN401 DP path but replaces HDMI/audio/info-packet handling to use APG-based audio and slightly different register layout.
- Key symbols/deps: custom HDMI attribute setup/reset, DP info-packet stop, DSC PPS packet emission, DP/HDMI audio setup/enable/disable, `enc42_se_enable_audio_clock()`, and constructor `dcn42_dio_stream_encoder_construct()`; depends on APG (`dcn31_apg.h`), VPG packet writes, DCN401 helpers, and legacy `enc1/enc3/enc35` shared routines.
- Risks/study notes: audio master/secondary packet sharing is explicit here (`DP_SEC_CNTL`, `DIG_FE_AUDIO_CNTL`), so packet disable order matters; compare with DCN401 when chasing HDMI infoframe or DP audio regressions because field locations changed (`HDMI_AUDIO_INFO_LINE` now in CONTROL0).

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.h`
- Purpose/integration: declarations and register-field list for DCN42 stream encoder support, especially APG-related audio control fields absent from DCN401.
- Key symbols/deps: `SE_COMMON_MASK_SH_LIST_DCN42(mask_sh)` mirrors the `.c` register usage and adds `DIG_FE_AUDIO_CNTL` fields; prototypes expose constructor, audio clock toggle, and HDMI reset helper.
- Risks/study notes: this header documents the architectural delta from DCN401; check it first when porting stream-encoder changes across generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.c`
- Purpose/integration: stub link encoder for virtual outputs; satisfies the link encoder interface without touching hardware and reports a simple default DP capability.
- Key symbols/deps: almost every function is a no-op returning success or doing nothing; `virtual_link_encoder_construct()` fills `link_encoder` identity fields, and `virtual_link_encoder_destroy()` frees the object.
- Risks/study notes: this intentionally hides real hardware behavior, so it is only useful for virtual/display-emulation paths; default max link cap is fixed to 4 lanes, `LINK_RATE_HIGH`, which may shape test assumptions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.h`
- Purpose/integration: single constructor declaration for the virtual link encoder.
- Key symbols/deps: depends only on `link_encoder.h`; exposes `virtual_link_encoder_construct()` for callers that manage allocation themselves.
- Risks/study notes: trivial header, but it marks the virtual encoder as a first-class backend alongside hardware encoders.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_stream_encoder.c`
- Purpose/integration: stub stream encoder for virtual displays; installs a mostly no-op `stream_encoder_funcs` table and provides an allocator helper.
- Key symbols/deps: all attribute/audio/packet/blanking callbacks are inert; `virtual_stream_encoder_construct()` validates `enc`/`bp`, and `virtual_stream_encoder_create()` allocates with `kzalloc_obj`.
- Risks/study notes: useful for control-plane tests only; absent audio/packet/state behavior means bugs in real encoder sequencing will not surface here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_stream_encoder.h`
- Purpose/integration: constructor and factory declarations for the virtual stream encoder.
- Key symbols/deps: depends on `stream_encoder.h`; exposes both `construct` and heap-allocating `create`.
- Risks/study notes: minimal surface, but callers must know whether they own allocation or want the convenience creator.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_cp_psp.h`
- Purpose/integration: interface contract between Display Core and PSP/CPLIB for per-stream protection features such as ASSR and stream configuration updates.
- Key symbols/deps: `cp_psp_stream_config` packages OTG/DIG/link/stream/DIO/PHY indices plus flags like `assr_enabled`, `mst_enabled`, `dp2_enabled`, `usb4_enabled`, and `dpms_off`; `cp_psp_funcs` supplies `enable_assr` and `update_stream_config`.
- Risks/study notes: this is a narrow ABI-like header; field semantics are positional and hardware-facing, so any layout/meaning drift must be coordinated with the PSP side.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_event_log.h`
- Purpose/integration: placeholder event-log dependency shim for Display Core.
- Key symbols/deps: defines `EVENT_LOG_AUX_REQ`, `EVENT_LOG_AUX_REP`, and `EVENT_LOG_CUST_MSG` as empty macros, so callsites compile without logging infrastructure.
- Risks/study notes: instrumentation is compiled out here; useful when auditing why AUX/customer event traces are absent in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_helpers.h`
- Purpose/integration: large DM-to-DC helper API surface covering GPU memory, EDID parsing, DP MST management, DPCD/AUX/I2C access, clock programming, panel settings, DMUB sync calls, and misc OS/display-manager hooks.
- Key symbols/deps: numerous exported functions such as `dm_helpers_dp_read_dpcd`, `dm_helpers_dp_mst_*`, `dm_set_dcn_clocks`, `dm_helper_dmub_aux_transfer_sync`, `dm_helpers_get_sbios_edid`, plus shared enums/opaque structs from `dc_types.h`, `dc.h`, and DMUB/AUX types.
- Risks/study notes: this is a major integration seam, not an implementation; any behavior inference must come from definitions elsewhere, but the function list shows DC’s dependencies on OS services, MST manager state, and firmware messaging.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_pp_smu.h`
- Purpose/integration: power-play / SMU interface definitions for display-driven clock, watermark, voltage, and pstate coordination across multiple ASIC families.
- Key symbols/deps: versioned structs `pp_smu_funcs_rv/nv/rn/vgh` expose family-specific callbacks like `set_display_count`, `set_wm_ranges`, `get_maximum_sustainable_clocks`, `set_voltage_by_freq`, `get_dpm_clock_table`; shared payload types include watermark sets and DPM clock tables.
- Risks/study notes: strongly ABI-shaped header with copied firmware structs and family splits; callers must dispatch on `pp_smu_ver` correctly because available callbacks and semantics differ materially by generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_services.h`
- Purpose/integration: central Display Manager service layer for register I/O, interrupts, PP/SMU access, DMUB commands, tracing, timing, logging, and ACPI hooks used throughout Display Core.
- Key symbols/deps: wrapper macros/functions like `dm_read_reg`, `generic_reg_update_ex`, `generic_reg_wait`, `dm_pp_*`, `dm_execute_dmub_cmd*`, `TRACE_SMU_MSG*`, and `PERF_TRACE`; depends on `dm_services_types.h`, logger interfaces, CGS indirect register access, and DC/DMUB types.
- Risks/study notes: many low-level macros here underpin the register programming seen in encoder files; mistakes in mask/shift pairing or wait timing propagate widely, so this header is key for understanding the hardware access model.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_services_types.h`
- Purpose/integration: shared data-model/types for DM services, especially PP clock states, watermark descriptors, display configuration, ACPI brightness caps, DMUB wait types, and PHY transition payloads.
- Key symbols/deps: enums `dm_pp_clock_type`, `dm_pp_clocks_state`, `dm_dmub_wait_type`, structs like `dm_pp_display_configuration`, `dm_pp_wm_sets_with_clock_ranges`, `dm_acpi_atif_backlight_caps`, and `dm_process_phy_transition_init_params`.
- Risks/study notes: this header defines many control-plane payloads consumed across PP/SMU/ACPI/DMUB boundaries; field units vary (`khz`, `us`, percentages, enum-encoded IDs), so unit mismatches are a common audit point.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/Makefile`
- Purpose/integration: build rules for the Display Mode Library subtree; applies FPU/no-FPU flags, tunes frame-size warnings, and conditionally assembles DML objects into `AMD_DISPLAY_FILES`.
- Key symbols/deps: `dml_ccflags`, `dml_rcflags`, dynamic `frame_warn_flag`, large `CFLAGS_*/CFLAGS_REMOVE_*` tables, and `ifdef CONFIG_DRM_AMD_DC_FP` gating of the actual object list including per-generation DML/FPU sources.
- Risks/study notes: this file is important for ABI/tooling because many DML objects require FPU codegen while also stripping no-FPU flags; frame warning thresholds depend on KASAN/KCSAN/Clang settings, so build behavior is config-sensitive.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.c`
- Purpose/integration: autogenerated/manual “HW gospel” bandwidth and mode-support calculator for DCN; computes scaling ratios, bandwidth, pipe counts, prefetch, watermarks, pstate margins, and chosen clock/voltage operating points inside `struct dcn_bw_internal_vars`.
- Key symbols/deps: top-level passes are `scaler_settings_calculation`, `mode_support_and_system_configuration`, `display_pipe_configuration`, and `dispclkdppclkdcfclk_deep_sleep_prefetch_parameters_watermarks_and_performance_calculation`; depends heavily on `dcn_calc_math` helpers and many `dcn_bw_internal_vars` arrays/constants such as `number_of_states_plus_one`.
- Risks/study notes: numerically dense, side-effect heavy, and intentionally non-kernel-style; there are obvious typo-like names and duplicated formula blocks, but comments explicitly warn against stylistic cleanup, so study it as a reference model rather than hand-optimized C.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.h`
- Purpose/integration: public prototypes for the four major DCN bandwidth-calculation passes.
- Key symbols/deps: includes `dc.h` and `dcn_calcs.h`; exposes the four functions operating on `struct dcn_bw_internal_vars`.
- Risks/study notes: thin header, but it defines the staged API boundary for any caller orchestrating DML computations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_math.c`
- Purpose/integration: lightweight math helper layer used by the DML calculator, providing NaN-tolerant min/max, ceil/floor/mod, integer-power, abs, and approximate log routines.
- Key symbols/deps: `dcn_bw_mod`, `dcn_bw_min2/max2/max3/max5`, `dcn_bw_floor2/ceil2`, `dcn_bw_pow`, `dcn_bw_log`; depends only on `os_types.h`, assertions, and raw bit-level float reinterpretation for log approximation.
- Risks/study notes: arithmetic is approximate and sometimes nonstandard (`mod` via integer truncation, recursive `pow`, bit-hack `log`); correctness is “model correctness” for DML, not general-purpose numerics, so avoid reusing outside this context.
