## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.c`
- Purpose: generic GPIO register programming for AMD display DC GPIO pins: save/restore pin state, open/close, read/write values, and switch modes.
- Important symbols: `store_registers`/`restore_registers` snapshot `MASK/A/EN`; `dal_hw_gpio_open` saves HW state before reconfiguring; `dal_hw_gpio_config_mode` maps `GPIO_MODE_*` to register writes; `GPIO_MODE_FAST_OUTPUT` uses `EN` toggling with `A` grounded for faster DDC-style signaling.
- Dependencies: relies on `reg_helper.h` macros (`REG_GET`, `REG_UPDATE`), `gpio_regs.h` register layout, and `hw_gpio.h` container/base types.
- Integration role: this is the common implementation used by derived GPIO types such as HPD, with higher layers accessing it through `struct hw_gpio_pin`.
- Risks/study notes: `GPIO_MODE_OUTPUT` and `GPIO_MODE_FAST_OUTPUT` do not explicitly set `EN` in `dal_hw_gpio_config_mode`, so enable behavior is delegated elsewhere or encoded in later writes; mux save/restore is stubbed out with TODOs, so future mux-enabled GPIOs need extra handling.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.h`
- Purpose: declares the base GPIO abstraction, per-pin vtable, register-description structs, and the concrete `struct hw_gpio`.
- Important symbols: `struct hw_gpio_pin_funcs` defines the public GPIO operations; `FROM_HW_GPIO_PIN`/`HW_GPIO_FROM_BASE` are the key downcast helpers; `struct hw_gpio` stores saved register state plus a `const struct gpio_registers *regs`.
- Dependencies: includes `gpio_regs.h` for register metadata and uses `enum gpio_id`, `enum gpio_mode`, `enum gpio_result`, and `struct dc_context` from surrounding GPIO/DC headers.
- Integration role: derived implementations fill `regs`, assign function tables, and reuse the common helpers declared here.
- Risks/study notes: header comments mention mux support and derived-class constructors, but `struct hw_gpio_mux_reg` is only declared, not used in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.c`
- Purpose: specializes generic GPIO support for HPD pins, including interrupt-mode reads and HPD debounce/delay configuration.
- Important symbols: `dal_hw_hpd_get_value` returns `DC_HPD_SENSE_DELAYED` when mode is `GPIO_MODE_INTERRUPT`; `dal_hw_hpd_set_config` writes connect/disconnect delay fields from `gpio_config_data`; `funcs` wires HPD into the common GPIO interface.
- Dependencies: uses `hw_gpio` base helpers, HPD-specific register metadata from `hpd_regs.h`, and allocation/helpers from `dm_services.h`.
- Integration role: `dal_hw_hpd_init` allocates and constructs an HPD pin object; `dal_hw_hpd_get_pin` exposes the embedded `hw_gpio_pin` to generic GPIO consumers.
- Risks/study notes: `dal_hw_hpd_init` checks `en > GPIO_DDC_LINE_MAX`, which is slightly surprising for HPD and worth verifying against shared numbering; config delay values are divided by 10 before programming, so caller units matter.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.h`
- Purpose: declares the HPD-specific GPIO wrapper and public constructors/accessors.
- Important symbols: `struct hw_hpd` extends `struct hw_gpio` with `regs`, `shifts`, and `masks`; `HW_HPD_FROM_BASE` performs the layered downcast.
- Dependencies: includes `hpd_regs.h`; depends on base GPIO/linkage types declared elsewhere.
- Integration role: lets ASIC-specific code create HPD objects with the correct register tables while higher layers still operate on `struct hw_gpio_pin`.
- Risks/study notes: the base/derived cast chain is deep (`hw_gpio_pin` -> `hw_gpio` -> `hw_hpd`), so correctness depends on the embedding layout staying stable.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_translate.c`
- Purpose: selects the correct GPIO translation backend for a given DCE/DCN hardware generation.
- Important symbols: `dal_hw_translate_init` switches on `enum dce_version` and dispatches to generation-specific `*_init` routines; `CONFIG_DRM_AMD_DC_SI` gates DCE6 support.
- Dependencies: includes a long list of generation-specific translator headers; depends on `enum dce_version`/`enum dce_environment`.
- Integration role: this is the runtime bridge from ASIC version detection to the proper `hw_translate_funcs` implementation.
- Risks/study notes: unsupported versions hit `BREAK_TO_DEBUGGER()` and return `false`; `dce_environment` is explicitly unused in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_translate.h`
- Purpose: declares the GPIO translation interface used to convert between register offsets/masks and logical GPIO identifiers.
- Important symbols: `struct hw_translate_funcs` exposes `offset_to_id` and `id_to_offset`; `struct hw_translate` is just a function-table holder.
- Dependencies: requires `enum gpio_id`, `struct gpio_pin_info`, and DCE enums from included headers upstream.
- Integration role: generation-specific backends populate this interface so the rest of DC can map GPIO resources without hardcoding per-ASIC tables.
- Risks/study notes: intentionally minimal; all real behavior lives in the selected backend.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hdcp/Makefile`
- Purpose: build glue for the HDCP subcomponent.
- Important symbols/configuration: defines `HDCP_MSG = hdcp_msg.o`, prefixes it with `$(AMDDALPATH)/dc/hdcp/`, and appends it to `AMD_DISPLAY_FILES`.
- Dependencies: relies on the surrounding DAL build variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: only `hdcp_msg.c` from this directory is compiled in this subset.
- Risks/study notes: no conditional build gating is present here; inclusion is delegated to parent makefiles.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hdcp/hdcp_msg.c`
- Purpose: transports HDCP 1.4/2.2 protocol messages over HDMI I2C or DP AUX/DPCD, keyed by signal type and HDCP message ID.
- Important symbols: `hdcp_cmd_is_read`, `hdcp_i2c_offsets`, and `hdcp_dpcd_addrs` are the core protocol tables; `hdmi_14_process_transaction` builds `i2c_command` payloads; `dpcd_access_helper` chunks AUX transfers and special-cases KSV FIFO reads; `dc_process_hdcp_msg` does validation, dispatch, and retries.
- Dependencies: uses `dm_helpers_submit_i2c`, `core_link_read_dpcd`, `core_link_write_dpcd`, `dc_link` capabilities, signal enums, and HDCP message/type definitions.
- Integration role: central message-processing entry point for HDCP authentication flows across HDMI and DP links.
- Risks/study notes: HDCP 2.2 currently reuses 1.4 transport handlers with `//todo version2.2`; invalid DPCD offsets like `0xFFFFFFFF` are table values and depend on callers never requesting unsupported messages; KSV FIFO path mutates both `data` and `length` in-loop and is worth reading carefully during debugging.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/Makefile`
- Purpose: conditionally adds HPO DisplayPort encoder objects to the AMD display build.
- Important symbols/configuration: all additions are gated by `CONFIG_DRM_AMD_DC_FP`; DCN31 contributes both stream and link encoder objects, DCN32/DCN42 only link encoders in this subset.
- Dependencies: relies on `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: controls per-generation HPO object inclusion.
- Risks/study notes: `AMD_DAL_HPO_DCN30` is appended but `HPO_DCN30` is not defined in this file, so its value must come from included make context.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.c`
- Purpose: implements DCN3.1 HPO DP link encoder control for 128b/132b DP2 link bring-up, training/test patterns, MST allocation, link PHY state reporting, and BIOS transmitter programming.
- Important symbols: `dcn31_hpo_dp_link_enc_enable/disable`; `dcn31_hpo_dp_link_enc_set_link_test_pattern` with extensive `DP_TEST_PATTERN_*` handling; `dcn31_hpo_dp_link_enc_update_stream_allocation_table` programs up to 4 VC rows then triggers `SAT_UPDATE`; `dcn31_hpo_dp_link_enc_set_throttled_vcp_size` converts fixed-point slots to `X/Y`; `dcn31_hpo_dp_link_enc_enable_dp_output` and `set_ffe` call VBIOS `transmitter_control`.
- Dependencies: register access via `reg_helper.h`, BIOS interface via `dc_bios`, fixed-point helpers, stream allocation structs, and link encoder base types.
- Integration role: hardware-facing implementation behind `struct hpo_dp_link_encoder_funcs` for DCN31-class HPO DP links.
- Risks/study notes: lane encoding only distinguishes 1, 2, and “else 4” lanes; `REG_WAIT` timing comments document expected HW latency and are useful for bring-up; failures in BIOS control paths only log and `BREAK_TO_DEBUGGER()`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h`
- Purpose: declares the DCN3.1 HPO DP link encoder type, constructor, public entry points, and the register/mask/shift description macros.
- Important symbols: `DCN3_1_HPO_DP_LINK_ENC_REG_LIST`, `DCN3_1_HPO_DP_LINK_ENC_REGS`, `DCN3_1_HPO_DP_LINK_ENC_MASK_SH_LIST`, and `struct dcn31_hpo_dp_link_encoder`.
- Dependencies: includes `link_encoder.h`; uses DAL register-field helper macros like `SRI`, `SRII`, `SE_SF`.
- Integration role: ASIC-specific resource tables instantiate these macros to feed the generic DCN31 implementation.
- Risks/study notes: register lists include 4 SAT VC rows and 4 VC rate controls, matching the `.c` implementation’s fixed-size handling.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.c`
- Purpose: implements DCN3.1 HPO DP stream encoding: clock/reset sequencing, blank/unblank, MSA and pixel-format programming, SDP/GSP packet emission, DSC PPS transport, stream-to-link mapping, and audio enablement.
- Important symbols: `dcn31_hpo_dp_stream_enc_set_stream_attribute` is the core timing/MSA packer; `dcn31_hpo_dp_stream_enc_update_dp_info_packets` pushes VSC/SPD/HDR/adaptive-sync packets through `vpg`; `dcn31_hpo_dp_stream_enc_set_dsc_pps_info_packet` sends 128-byte PPS over GSP11-14; `dcn31_hpo_dp_stream_enc_audio_*` couples SDP audio control with `apg`.
- Dependencies: depends on `vpg`, `apg`, timing/color enums, `reg_helper.h`, and DP infoframe constants.
- Integration role: generation-specific implementation behind `struct hpo_dp_stream_encoder_funcs` for HPO stream generation.
- Risks/study notes: interlace is explicitly unsupported and breaks to debugger; enabling CRC is hardcoded in unblank “for debug”; `dmdata_packet_enabled` is read but unused in `update_dp_info_packets`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.h`
- Purpose: declares the DCN3.1 HPO DP stream encoder type and its register/mask/shift metadata.
- Important symbols: manual `MSA_DATA_LANE_[0-3]` masks/shifts for easier MSA packing; `DCN3_1_HPO_DP_STREAM_ENC_REG_LIST`; `struct dcn31_hpo_dp_stream_encoder`; constructor prototype.
- Dependencies: includes `dcn30_vpg.h`, `dcn31_apg.h`, and `stream_encoder.h`.
- Integration role: lets platform code instantiate encoder objects with concrete register tables while reusing the common implementation.
- Risks/study notes: the mask/shift structs already include a DCN4.2-only `DP_STREAM_ENC_APG_CLOCK_EN` field so the same type can span newer hardware.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.c`
- Purpose: thin DCN3.2 wrapper around the DCN3.1 HPO DP link encoder implementation.
- Important symbols: `dcn32_hpo_dp_link_enc_is_in_alt_mode` duplicates the alt-mode check; `dcn32_hpo_dp_link_encoder_funcs` mostly reuses DCN31 handlers; `hpo_dp_link_encoder32_construct` installs the DCN32 function table.
- Dependencies: includes both DCN31 and DCN32 headers plus `reg_helper.h`.
- Integration role: version-specific constructor/function-table selection without reimplementing common link logic.
- Risks/study notes: code duplication is very high; behavior differences are limited to the function-table identity in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn32/dcn32_hpo_dp_link_encoder.h`
- Purpose: exposes DCN3.2-specific mask/shift macro definitions and constructor prototype.
- Important symbols: `DCN3_2_HPO_DP_LINK_ENC_MASK_SH_LIST`; `hpo_dp_link_encoder32_construct`; `dcn32_hpo_dp_link_enc_is_in_alt_mode`.
- Dependencies: depends on DCN31 register/shift/mask structs even though it includes only `link_encoder.h` directly here.
- Integration role: hardware tables for DCN32 can differ at the macro level while still using the DCN31 struct layout.
- Risks/study notes: `dcn32_hpo_dp_link_enc_is_in_alt_mode` is declared twice; header guard comment says `DCN32` correctly, unlike the DCN42 header below.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c`
- Purpose: DCN4.2 HPO DP link encoder wrapper with a trimmed `read_state` implementation.
- Important symbols: `dcn42_hpo_dp_link_enc_read_state` only reads 3 VC rows and 3 VC rate controls; function table reuses DCN31 behavior for most operations and DCN32 alt-mode check.
- Dependencies: builds on DCN31/DCN32 link encoder code and register helper macros.
- Integration role: generation-specific function table for newer hardware that appears to expose fewer SAT/VC counters in this implementation.
- Risks/study notes: the reduced state footprint is the main visible behavioral difference; if higher layers expect 4 entries, this specialization matters.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.h`
- Purpose: declares the DCN4.2 link encoder constructor.
- Important symbols: only `hpo_dp_link_encoder42_construct` is exposed.
- Dependencies: includes `link_encoder.h` but depends on DCN31 types in the constructor signature.
- Integration role: header surface for wiring DCN4.2 resources into the shared implementation.
- Risks/study notes: end-of-guard comment incorrectly says `__DAL_DCN32_HPO_DP_LINK_ENCODER_H__`, suggesting a copy-forward header update.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/Makefile`
- Purpose: build manifest for HUBBUB implementations across many DCN generations.
- Important symbols/configuration: gated by `CONFIG_DRM_AMD_DC_FP`; appends one object per generation directory from DCN10 through DCN42.
- Dependencies: relies on `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Integration role: selects the per-generation memory hub / arbitration backend at build time.
- Risks/study notes: purely declarative; no per-generation conditions beyond the top-level feature flag.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.c`
- Purpose: DCN1 HUBBUB implementation for watermarks, self-refresh and pstate control, DCHUB aperture programming, DCC capability calculation, soft reset, and global timer access.
- Important symbols: `hubbub1_program_*_watermarks` update four watermark sets with optional “safe_to_lower” semantics; `hubbub1_verify_allow_pstate_change_high` polls debug bits and can force pstate allow to avoid hangs; `hubbub1_get_dcc_compression_cap` derives DCC mode from pixel format, swizzle, access direction, and detile-buffer sizing.
- Dependencies: uses register helpers, `dc->debug` knobs, watermark structs, surface format/swizzle enums, and DCHUB init data.
- Integration role: base HUBBUB behavior reused conceptually by later generations, especially the watermark helpers and DCC decision logic.
- Risks/study notes: the pstate “force allow” fallback is a strong workaround that changes hardware behavior after timeout; DCC support is limited to graphics RGB formats in this subset; `dchub_initialzied` is misspelled in the struct field update but likely matches external definition.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.h`
- Purpose: declares the DCN1 HUBBUB register table, field metadata, concrete struct, and helper prototypes.
- Important symbols: huge `struct dcn_hubbub_registers`; macro families `HUBBUB_REG_LIST_*`, `HUBBUB_MASK_SH_LIST_*`, and field-list macros that feed ASIC register tables; `struct dcn10_hubbub` stores register metadata, watermark cache, and debug index.
- Dependencies: includes `core_types.h` and `dchubbub.h`; uses a large set of register field macros.
- Integration role: foundational HUBBUB type/metadata header reused by later DCN generations via extension.
- Risks/study notes: this header is effectively the ABI contract between generic HUBBUB code and per-ASIC register packs; the mask struct ends with `URGENT_ZERO_SIZE_REQ_EN` as `uint8_t`, unlike most mask fields which are `uint32_t`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.c`
- Purpose: DCN2 HUBBUB adds VM context initialization, updated DCHUB system aperture programming, enhanced DCC rules, ref-clock querying, and richer state reads.
- Important symbols: `hubbub2_init_vm_ctx` and `hubbub2_init_dchub_sys_ctx` program VMID/page-table state; `hubbub2_get_dchub_ref_freq` derives DCHUB ref clock from global timer divider; `hubbub2_program_watermarks` reuses DCN1 helpers but has a pstate-support transition exception.
- Dependencies: depends on `dcn20_vmid`, `clk_mgr`, VM fault/status registers, and DCN1 watermark/self-refresh helpers.
- Integration role: evolution of HUBBUB for DCN2-class ASICs, especially around GPUVM and system aperture control.
- Risks/study notes: `hubbub2_read_state` appears to assign `DCN_VM_FAULT_ADDR_LSB` into `vm_fault_addr_msb`, which looks like a copy/paste bug; duplicate macro definitions (`REG`, `CTX`, `FN`) are harmless but noisy.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.h`
- Purpose: extends the DCN1 HUBBUB declarations for DCN2 VM registers, masks, and runtime state.
- Important symbols: `struct dcn20_hubbub` adds `num_vmid`, `vmid[16]`, `detile_buf_size`, buffer sizing fields, and an SDPIF-rate-limit flag; `HUBBUB_REG_LIST_DCN20` and `HUBBUB_MASK_SH_LIST_DCN20` add VM/system-aperture coverage.
- Dependencies: includes `dcn10_hubbub.h` and `dcn20_vmid.h`.
- Integration role: shared header for DCN2+ HUBBUB implementations in this subset.
- Risks/study notes: several fields are declared here but not exercised in the visible `.c` subset, so later generations likely consume more of this struct.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.c`
- Purpose: lightweight DCN2.01 HUBBUB specialization.
- Important symbols: `hubbub201_program_watermarks` only programs urgent and pstate watermarks, omitting stutter watermark programming; `hubbub201_funcs` disables VM init callbacks (`NULL`) and reuses most DCN2 behavior.
- Dependencies: builds on DCN20 types/functions and DCN1 watermark helpers.
- Integration role: variant constructor/function table for a cut-down HUBBUB feature set.
- Risks/study notes: omission of stutter watermark programming is the main behavioral difference and likely reflects hardware or product constraints.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.h`
- Purpose: declares DCN2.01 register/mask lists and constructor.
- Important symbols: `HUBBUB_REG_LIST_DCN201` is smaller than DCN20, only carrying common + VM watermark + CRC registers; `HUBBUB_MASK_SH_LIST_DCN201` is likewise trimmed.
- Dependencies: includes `dcn20_hubbub.h`.
- Integration role: pairs with the DCN201 constructor to define the reduced register surface.
- Risks/study notes: header confirms that the DCN201 specialization intentionally lacks the broader VM aperture register set used by full DCN20.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.c`
- Purpose: DCN2.1 HUBBUB adds DCHVM/rIOMMU initialization plus expanded watermark programming for VM-row urgency/stutter/pstate controls.
- Important symbols: `dcn21_dchvm_init` initializes host VM and waits for `RIOMMU_ACTIVE`/`HOSTVM_PREFETCH_DONE`; `hubbub21_program_*_watermarks` mirror each main watermark into corresponding VM-row fields; `hubbub21_apply_DEDCN21_147_wa` rewrites watermark A as a workaround trigger.
- Dependencies: Linux delay helpers, DCN20 VMID setup, DCHVM/HVM registers, and DCN1 self-refresh helpers.
- Integration role: more advanced HUBBUB backend for Renoir-class hardware with DCHVM support and richer arbitration tuning.
- Risks/study notes: there are multiple apparent copy/paste defects: B/C/D frac-urgency updates use `watermarks->a` and cache `hubbub1->watermarks.a`; several VM-row SR-exit writes for B/C/D target `_A`; `hubbub21_program_pstate_watermarks` sets `wm_pending = false` in one lowering branch, which can erase earlier pending state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.h`
- Purpose: DCN2.1 HUBBUB register/mask declarations for HVM/DCHVM and VM-row watermark fields.
- Important symbols: `HUBBUB_HVM_REG_LIST`, `HUBBUB_MASK_SH_LIST_HVM`, and `HUBBUB_REG_LIST_DCN21`; public prototypes for DCHVM init and DCN21 watermark helpers.
- Dependencies: includes `dcn20_hubbub.h`.
- Integration role: exposes the extra register surface needed by the DCN21 implementation.
- Risks/study notes: the mask list makes the VM-row mirror behavior explicit, which helps explain the extra writes in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.c`
- Purpose: DCN3 HUBBUB specialization with updated DCC swizzle/compression logic, watermark propagation helpers, pstate-force control, and register-state reads for DET/compbuf blocks.
- Important symbols: `hubbub3_program_watermarks` reuses DCN21 watermark helpers but relaxes self-refresh writes unless lowering or disabling stutter; `hubbub3_get_dcc_compression_cap` exposes richer `dcc_controls`; `hubbub3_force_wm_propagate_to_pipes`, `hubbub3_force_pstate_change_control`, and `hubbub3_init_watermarks` are operational helpers.
- Dependencies: depends on DCN20 base struct, DCN21 watermark routines, VMID setup, and register helpers.
- Integration role: HUBBUB backend for DCN3-class hardware with larger detile buffer (`184 KB`) and expanded DCC capability reporting.
- Risks/study notes: DCC logic adds more swizzle modes and output flags, so this file is the key place to compare compression capability changes across generations; self-refresh control is only written conditionally in `program_watermarks`, unlike earlier generations.
