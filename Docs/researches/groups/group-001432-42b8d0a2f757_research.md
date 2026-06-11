## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hw_shared.h`
- Purpose: shared hardware-facing constants, enums, and data layouts reused across AMD display pipeline blocks.
- Important symbols: topology limits (`MAX_PIPES`, `MAX_LINKS`, encoder counts), gamma/PWL structs (`gamma_curve`, `curve_points`, `pwl_params`), tetrahedral LUT containers (`tetrahedral_*`, `tetrahedral_params`), color/degamma/regamma enums, test-pattern enums, and `audio_cea_channels`.
- Dependencies/integration: includes `os_types.h`, `fixed31_32.h`, `dc_hw_types.h`; many later headers consume these limits and color/LUT types.
- Risks/study notes: several arrays are hardware-sized and easy to overrun if callers ignore fixed maxima; unions in LUT/PWL structs mean mode flags must stay consistent with active payload; audio speaker mapping bitfields are compact but hardware-semantic and error-prone.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/ipp.h`
- Purpose: abstract interface for the Input Pixel Processor block.
- Important symbols: `input_pixel_processor`, `ipp_funcs`, prescale enums/params, overlay color-space enum, and callbacks for cursor programming, setup/bypass, prescale, LUT load, and degamma programming.
- Dependencies/integration: builds on `hw_shared.h` and `dc_hw_types.h`; consumes shared PWL/gamma types and DC cursor/color structs.
- Risks/study notes: this is pure vtable-style API, so behavior depends entirely on per-ASIC implementations; `MAXTRIX_*` names are typoed but part of the visible interface; callers must match `ipp_setup`/`ipp_program_*` sequencing to hardware expectations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/link_encoder.h`
- Purpose: declares the low-level link encoder interface for HDMI/DP/LVDS/analog output and newer HPO DP link encoders.
- Important symbols: `encoder_init_data`, `encoder_feature_support` bitfield flags, `link_encoder`/`link_encoder_funcs`, `link_enc_assignment`, DP2 training/test enums, `hpo_dp_link_encoder` and its vtable.
- Dependencies/integration: depends on graphics object IDs, signal/DC types, link training/settings, MST allocation tables, and pipe context types; resource management code assigns these encoders to links/streams.
- Risks/study notes: assignment and alt-mode handling are stateful and easy to desynchronize; many callbacks affect PHY state directly, so wrong call order can break training/FEC/MST; `link_enc_assignment` uses engine ID rather than PHY ID, which matters for DPIA mapping logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mcif_wb.h`
- Purpose: interface for MCIF writeback buffer/arbitration/IRQ control and frame dumping.
- Important symbols: writeback format enum `mmhubbub_wbif_mode`, arbitration/IRQ parameter structs, `mcif_wb_frame_dump_info`, `mcif_wb`, and `mcif_wb_funcs`.
- Dependencies/integration: uses `dc_hw_types.h` for scaler and buffer parameter types; sits on the display writeback path.
- Risks/study notes: frame dump API exposes raw buffer pointers and pitches, so format/stride mismatches are a clear hazard; arbitration/watermark tuning is hardware-specific and likely timing-sensitive.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mem_input.h`
- Purpose: abstraction for front-end memory input/HUBP programming, VM setup, watermarks, cursor, and flip handling.
- Important symbols: watermark structs (`dcn_watermarks`, `union dcn_watermark_set`, `dce_watermarks`), `mem_input`, VM aperture/context structs, and the large `mem_input_funcs` vtable.
- Dependencies/integration: includes high-level `dc.h`, graph object IDs, DML display-mode register structs, and DML2 DCHUB watermark register types; this is a bridge between mode-calculation output and hardware programming.
- Risks/study notes: the unioned watermark representation changes shape across generations (`legacy` vs `dcn4x`), so callers must know which variant is valid; flip/address programming and VM programming are heavily stateful and prone to race or stale-address bugs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mpc.h`
- Purpose: declares the Multiple Pipe/Plane Combiner interface, tree model, and post-blend color-management hooks.
- Important symbols: blend/alpha enums, `mpcc_blnd_cfg`, `mpcc`, `mpc_tree`, `mpc`, register-state structs, and a very large `mpc_funcs` table covering tree edits, CSC/gamma/LUT programming, DWB muxing, RMU acquisition, and fast-load RMCM flow.
- Dependencies/integration: consumes `hw_shared.h`, `transform.h`, `dc_types.h`; it is the center point where DPP outputs become OPP inputs and where 1D/3D LUTs are applied.
- Risks/study notes: tree integrity is crucial because MPCC nodes model hardware mux state; RMU/LUT APIs have paired acquire/release and bank-selection semantics that are easy to leak or mismatch; comments show both legacy and newer RMCM programming paths coexist.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/opp.h`
- Purpose: interface for Output Pixel Processor functions such as formatter, dithering, pattern generation, stereo, and register-state readback.
- Important symbols: clamping and bit-depth-reduction structs, regamma/gamma helper structs, `output_pixel_processor`, `opp_grph_csc_adjustment`, `oppbuf_params`, and `opp_funcs`.
- Dependencies/integration: includes `hw_shared.h`, `dc_hw_types.h`, `transform.h`, `mpc.h`; OPP consumes MPC output and feeds OPTC/stream encoders.
- Risks/study notes: bitfield-packed `bit_depth_reduction_params.flags` mirrors hardware fields and is easy to misuse; `mpcc_disconnect_pending[MAX_PIPES]` shows OPP also tracks topology transitions, not just pixel formatting; several gamma helper structs imply substantial software preprocessing before register writes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/optc.h`
- Purpose: concrete DCN OPTC/OTG structure plus exported `optc1_*` helpers for timing-generator operations.
- Important symbols: `struct optc` extends `timing_generator` with register tables, timing limits, offsets, original timing cache, and signal/max-frame metadata; function declarations cover timing validation/programming, interrupts, blanking, stereo, CRC, and DSC-related helpers.
- Dependencies/integration: includes `timing_generator.h`; concrete implementations back the generic TG vtable used across resource and IRQ code.
- Risks/study notes: this file mixes structure definition with one generation’s helper prototypes, so version-specific behavior is centralized here; many fields are hardware minima/maxima that likely gate validation before programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/panel_cntl.h`
- Purpose: panel/backlight control abstraction for embedded panels.
- Important symbols: `MAX_BACKLIGHT_LEVEL`, saved register snapshot struct, `panel_cntl_funcs`, init data, and `panel_cntl`.
- Dependencies/integration: depends on `dc_types.h`; link-service eDP flows likely call into implementations of this interface for backlight/power sequencing.
- Risks/study notes: stored register fields imply suspend/resume or init replay sensitivity; backlight API uses fixed-point-like `backlight_pwm_u16_16`, so scale interpretation matters.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/pg_cntl.h`
- Purpose: power-gating control interface for display hardware resources.
- Important symbols: `pg_cntl`, per-pipe and global enable tracking arrays, and `pg_cntl_funcs` for DSC, HUBP/DPP, HPO, clocks, MPCC, OPP, OPTC, DWB, memory, and DIO gating.
- Dependencies/integration: includes `dc.h`, `dc_types.h`, `hw_shared.h`; uses `MAX_PIPES` and enum sizes defined elsewhere.
- Risks/study notes: state is duplicated in software arrays and hardware, so drift is a risk; function granularity suggests per-resource power transitions can happen independently and must match current topology.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/stream_encoder.h`
- Purpose: declares stream-encoder interfaces for legacy DIG paths and HPO DP stream encoders, including info packets, audio, blank/unblank, DSC, and metadata.
- Important symbols: DP pixel/depth enums, `audio_clock_info`, `encoder_info_frame`, `encoder_unblank_param`, `stream_encoder`/`stream_encoder_funcs`, `enc_state`, `hpo_dp_stream_encoder` and its state/vtable.
- Dependencies/integration: depends on `audio_types.h` and `hw_shared.h`; collaborates with OPP/OPTC timing and link-encoder/link-service code.
- Risks/study notes: a single interface covers HDMI, DVI, LVDS, and DP, so callers must select the right path carefully; DSC and metadata programming add packet-timing complexity; mapping stream-to-link encoder is explicit and likely must stay synchronized with link resource assignment.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/timing_generator.h`
- Purpose: generic timing-generator type system and vtable for OTG/CRTC control.
- Important symbols: timing/position structs, DRR/long-vtotal parameters, stereo flags, CRC types/params, `dcn_otg_state`, `dcn_optc_reg_state`, `timing_generator`, and `timing_generator_funcs`.
- Dependencies/integration: only includes `hw_shared.h` directly, but references many DC timing/color/link enums and structs defined elsewhere; this is the core abstraction used by OPP, resource, and IRQ layers.
- Risks/study notes: the vtable is large and spans enable/disable, sync, DRR, ODM, CRC, DSC, and trigger control, so per-generation implementations can diverge subtly; several APIs expose double-buffer/update-lock timing, a common source of state bugs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/transform.h`
- Purpose: abstraction for DPP/transform operations: scaling, gamut remap, line-buffer config, regamma/degamma, and some IPP-style helpers.
- Important symbols: colorimetry and quantization enums, scaling structs (`scaler_data`, `scaling_ratios`, `line_buffer_params`), `transform`, `transform_funcs`, filter-table accessors, and `dpp_caps`.
- Dependencies/integration: includes `hw_shared.h`, `dc_hw_types.h`, `fixed31_32.h`, and SPL scaler types; consumed by higher layers building scaling params and color pipelines.
- Risks/study notes: interface spans both geometric scaling and color processing, so setup order matters; `dpp_caps` embeds a function pointer for line-buffer partition calculation, showing capability-dependent math is delegated rather than uniform.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/vmid.h`
- Purpose: minimal VMID register layout and page-table configuration types.
- Important symbols: `dcn_vmid_registers` and `dcn_vmid_page_table_config`.
- Dependencies/integration: includes `core_types.h` and `dchubbub.h`; intended for HUBBUB/VM setup code rather than general pipeline programming.
- Risks/study notes: addresses are 64-bit and split into HI/LO register pairs, so truncation/order bugs are a concern; header is intentionally narrow and does not define programming routines.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/vpg.h`
- Purpose: small abstraction for Video Packet Generator control.
- Important symbols: opaque `vpg`, `vpg_funcs` with generic info-packet update and power on/off, and `vpg` context struct.
- Dependencies/integration: depends on `dc_context` and `dc_info_packet`; stream encoder structs hold `vpg *`.
- Risks/study notes: packet update API is generic by packet index and immediate-update flag, so packet numbering conventions live elsewhere and must stay aligned.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_enc_cfg.h`
- Purpose: interface for dynamic assignment of DIG link encoder resources to links/streams.
- Important symbols: init/copy/assign/unassign/validate helpers, accessors for streams/links/encoders, availability checks, and transient-mode switch.
- Dependencies/integration: includes `core_types.h`; operates on `dc`, `dc_state`, `dc_stream_state`, `dc_link`, and `link_encoder` objects managed by the resource system.
- Risks/study notes: transient mode explicitly exposes old/new assignment overlap during commits, so callers must understand which state is authoritative; assignment validation is critical because runtime code depends on these mappings being coherent.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_hwss.h`
- Purpose: function-pointer interface for per-link hardware sequencing.
- Important symbols: `link_hwss_ext` for DP/HPO-specific link operations and `link_hwss` for mandatory stream/audio setup/reset/output callbacks.
- Dependencies/integration: forward-declares `dc_link`, `link_resource`, `pipe_ctx`, `audio_output`; sits between generic link-service policy and hardware-specific encoder programming.
- Risks/study notes: comments distinguish optional vs mandatory callbacks, so missing implementations are an expected control path in some cases; sequencing mistakes here directly affect bring-up and teardown.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_service.h`
- Purpose: private top-level link component API; comment block explicitly documents layering and encapsulation rules between DM, DC, and link internals.
- Important symbols: `link_service`, `link_init_data`, `ddc_service_init_data`, factory/destruction routines, and a very large vtable covering detection, resource queries, validation, DPMS, DDC/AUX, DP capabilities, PHY control, IRQ handling, eDP panel control, CTS/test, and tracing.
- Dependencies/integration: includes `core_types.h`; this is the only intended function-pointer entry point from DC into link subcomponents.
- Risks/study notes: interface breadth makes it easy to add leaky coupling; comments strongly discourage adding new APIs casually; many methods are policy-rich and stateful, especially eDP replay/PSR/backlight flows.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h`
- Purpose: macro and helper layer for MMIO register access, field packing/unpacking, polling, indirect register access, and deferred register-sequence execution.
- Important symbols: `REG_READ/WRITE`, `REG_SET/GET/UPDATE` families, indirect `IX_REG_*` macros, `REG_WAIT`, register-sequence macros, and generic helper function declarations.
- Dependencies/integration: relies on caller-defined `CTX`, `REG`, and field-descriptor macros plus `dm_services.h`; used pervasively by ASIC-specific register programming code.
- Risks/study notes: macro-heavy API hides side effects and return values, so misuse is easy; callers must provide the expected macro environment exactly; batched sequence APIs suggest performance-sensitive or timing-sensitive programming paths.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/resource.h`
- Purpose: central resource-management API for display pipes, clocks, encoders, pool construction, topology edits, and validation.
- Important symbols: `resource_caps`, `resource_straps`, `resource_create_funcs`, pipe topology enum `pipe_type`, and many helpers for OTG/OPP/DPP acquisition, ODM/MPC slice updates, topology queries, clock resource mapping, scaling/audio setup, sync management, and DP test-harness resource overrides.
- Dependencies/integration: includes `core_types.h`, `core_status.h`, ASIC/SMU headers, and effectively coordinates all major hardware abstractions declared in neighboring headers.
- Risks/study notes: this is a control-plane hub with many topology mutations and implicit invariants; comments around pipe roles are valuable and worth studying first; several “find free pipe” helpers indicate resource reuse policy is performance-sensitive, not just functional.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/soc_and_ip_translator.h`
- Purpose: small factory-backed translator from DC version/configuration into DML2 SoC and IP capability structures.
- Important symbols: `soc_and_ip_translator_funcs`, `soc_and_ip_translator`, create/destroy helpers.
- Dependencies/integration: includes `dc.h` and `dml_top_soc_parameter_types.h`; bridges display-core state to DML2 modeling inputs.
- Risks/study notes: interface is intentionally tiny, so version-specific logic lives in implementations not shown; created object lifetime must be managed explicitly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/vm_helper.h`
- Purpose: helper state for tracking VMID usage across HUBP instances.
- Important symbols: `MAX_HUBP`, `vmid_usage`, `vm_helper`, and init/mark-used helpers.
- Dependencies/integration: depends on `dc_types.h`; likely supports resource or VM programming flows that need lightweight VMID allocation bookkeeping.
- Risks/study notes: `vmid_usage[2]` is unexplained in this header, so semantics must be confirmed in implementation; fixed HUBP count mirrors other hardware maxima and should be kept generation-aware.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/Makefile`
- Purpose: build manifest for the DC IRQ subcomponent across DCE/DCN generations.
- Important symbols/configuration: base `irq_service.o`, per-generation object lists (`IRQ_DCE60`, `IRQ_DCN1`, `IRQ_DCN42`, etc.), `CONFIG_DRM_AMD_DC_SI` gating for DCE6x, and accumulation into `AMD_DISPLAY_FILES`.
- Dependencies/integration: ties versioned IRQ implementations into the overall AMD display build via `$(AMDDALPATH)/dc/irq/...`.
- Risks/study notes: file is declarative but reveals supported ASIC generations and naming conventions; missing an entry here would silently exclude a generation-specific implementation from the build.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.c`
- Purpose: DCE11 IRQ-service implementation with source tables, HPD ack logic, vblank enable behavior, and IV source-to-DC IRQ translation.
- Important symbols: `hpd_ack`, dummy/vblank helpers, macro-generated `irq_source_info_dce110[]`, `to_dal_irq_source_dce110`, `dce110_vblank_set`, and constructor/create routines.
- Dependencies/integration: uses `dm_services`, logger, DCE11 register headers, IV source ID headers, DC current-state access, and generic `dal_irq_service_*` helpers.
- Risks/study notes: `dce110_vblank_set` derives pipe index from IRQ enum and indexes `current_state->res_ctx.pipe_ctx`, so enum layout and `MAX_PIPES` must stay consistent; HPD ack flips interrupt polarity based on sensed state, which is subtle and hardware-specific.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.h`
- Purpose: public declarations for the DCE11 IRQ service implementation and shared helper functions reused by other generations.
- Important symbols: create function, `to_dal_irq_source_dce110`, dummy set/ack helpers, and `dce110_vblank_set`.
- Dependencies/integration: includes the generic `irq_service.h`; later DCE/DCN variants reuse these helpers rather than redefining them.
- Risks/study notes: this header is more than a local declaration file because it exports shared utility entry points used cross-generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- Purpose: DCE12 IRQ-service implementation using SoC15-style base/offset macros while reusing DCE11 source translation and vblank helper behavior.
- Important symbols: `IRQ_REG_ENTRY`, macro-generated `irq_source_info_dce120[]`, `irq_service_funcs_dce120`, constructor/create.
- Dependencies/integration: includes DCE12 offset/mask headers, SoC15/Vega10 IP offsets, and reuses `dce110_vblank_set` plus `to_dal_irq_source_dce110`.
- Risks/study notes: most logic is table construction, so correctness depends on register macro definitions; reuse of DCE11 translator implies identical interrupt source numbering semantics across these generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.h`
- Purpose: minimal declaration header for creating the DCE12 IRQ service.
- Important symbols: `dal_irq_service_dce120_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: no translator/helper declarations here because DCE12 leans on DCE11 shared functions from the `.c` side.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.c`
- Purpose: DCE6 IRQ-service implementation for older hardware, with its own VBLANK source IDs and different register layout.
- Important symbols: local `VISLANDS30_IV_SRCID_D*_VBLANK` defines, macro-generated `irq_source_info_dce60[]`, `to_dal_irq_source_dce60`, constructor/create.
- Dependencies/integration: includes Linux slab, DCE6 register headers, reuses DCE11 dummy/vblank helpers, and maps legacy LB VBLANK registers instead of later CRTC vertical interrupt registers.
- Risks/study notes: this generation diverges more than DCE8/11/12, especially in VBLANK wiring; `vblank_irq_info_funcs_dce60` has no set/ack callbacks, so enable/ack behavior is intentionally different from later chips.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.h`
- Purpose: declarations for DCE6 IRQ service creation and source translation.
- Important symbols: `to_dal_irq_source_dce60` and `dal_irq_service_dce60_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: unlike some other per-generation headers, this one exposes its translator because it is not shared from DCE11.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.c`
- Purpose: DCE8 IRQ-service implementation, structurally close to DCE11 but using older DCE8 register headers and DCE-style HPD register naming.
- Important symbols: macro-generated `irq_source_info_dce80[]`, reuse of `dce110_vblank_set`, DCE11 dummy helpers, constructor/create.
- Dependencies/integration: includes DCE8 register headers and Vislands IV source IDs; `irq_service_funcs_dce80` reuses `to_dal_irq_source_dce110`.
- Risks/study notes: like DCE12, most risk is in correct table wiring; sharing DCE11 source translation means interrupt source IDs must remain compatible.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.h`
- Purpose: minimal create declaration for DCE8 IRQ service.
- Important symbols: `dal_irq_service_dce80_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: translation/helper reuse is implicit through the `.c` file, not the header API.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c`
- Purpose: DCN1 IRQ-service implementation with DCN-specific source translation and register tables for HPD, HUBP flip, OTG vstartup/vline/vupdate interrupts.
- Important symbols: `to_dal_irq_source_dcn10`, `IRQ_REG_ENTRY`, `irq_source_info_dcn10[]`, and constructor/create routines.
- Dependencies/integration: includes DCN1 offset/mask headers, SoC15/Vega10 base offsets, IRQ source ID headers, and reuses DCE11 dummy helpers only.
- Risks/study notes: DCN semantic mapping differs from DCE: VBLANK is sourced from OTG `VSTARTUP`, PFLIP comes from HUBP requestor interrupts, and `VUPDATE` maps to “no lock” events; those differences matter for anyone comparing interrupt behavior across generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.h`
- Purpose: minimal declaration header for DCN1 IRQ service creation.
- Important symbols: `dal_irq_service_dcn10_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: all translation specifics stay private to the implementation; callers only see the factory entry point.
