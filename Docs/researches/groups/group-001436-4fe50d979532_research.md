## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.c`
- Purpose: implements AMD DC’s standard DisplayPort 8b/10b training policy: choose timing/patterns, pick LTTPR mode, run clock recovery (CR) and channel equalization (EQ), and handle repeater-by-repeater training.
- Key symbols: `decide_8b_10b_training_settings()`, `dp_decide_8b_10b_lttpr_mode()`, `perform_8b_10b_clock_recovery_sequence()`, `perform_8b_10b_channel_equalization_sequence()`, `dp_perform_8b_10b_link_training()`. AUX read interval helpers convert DPCD timing fields into microsecond waits.
- Dependencies: heavy use of shared DP helpers from `link_dpcd.h`, `link_dp_phy.h`, and capability queries (`dp_is_lttpr_present`, `decide_*_training_pattern`, `dp_get_lane_status_and_lane_adjust`, `dp_decide_lane_settings`, `repeater_training_done`).
- Integration/risk/study notes: central control loop for non-DPIA DP training. It mixes 8b/10b and some 128b/132b timing cases in helpers, so encoding-format gates matter. Retry behavior is safety-critical: CR stops on max swing or repeated identical requests, while EQ can downgrade failures into `EQ_FAIL_CR_PARTIAL`. Vendor interop paths exist (`lttpr_early_tps2`, VBIOS LTTPR policy), so regressions here would likely appear only on specific retimers/dongles.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.h`
- Purpose: public interface for the standard 8b/10b training implementation.
- Key symbols/config: `LINK_TRAINING_MAX_CR_RETRY` = 100 and `LINK_TRAINING_MAX_RETRY_COUNT` = 5 bound training loops; prototypes expose settings selection, LTTPR mode decision, CR/EQ subphases, and full training.
- Dependencies: includes only `link_dp_training.h`; concrete helpers live in the `.c`.
- Integration/risk/study notes: this header defines the retry policy consumed by multiple implementations, including vendor-specialized training files, so changes here alter cross-file behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.c`
- Purpose: implements a simplified “skip AUX” training path that only drives hardware patterns and waits fixed training intervals.
- Key symbols: `dp_perform_link_training_skip_aux()`.
- Dependencies: uses generic training setup (`dp_decide_training_settings`, `override_training_settings`) plus PHY programming helpers (`dp_set_hw_training_pattern`, `dp_set_hw_lane_settings`, `dp_set_hw_test_pattern`).
- Integration/risk/study notes: no lane-status reads or sink feedback; success is assumed and always logged as `LINK_TRAINING_SUCCESS`. This is useful for special modes/tests but inherently riskier than normal DP training because it cannot react to receiver requests or failures.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.h`
- Purpose: declaration surface for AUX-less training.
- Key symbols: `dp_perform_link_training_skip_aux()`.
- Dependencies: includes shared training definitions from `link_dp_training.h`.
- Integration/risk/study notes: very small API, implying AUX-less behavior is intentionally isolated from the normal training stack.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.c`
- Purpose: trains USB4 DPIA/DP tunneling links, including both DPCD traffic and USB4 `SET_CONFIG` message sequencing for transparent and non-transparent LTTPR modes.
- Key symbols/config: `dpia_configure_link()`, `core_link_send_set_config()`, `dpia_training_cr_*()`, `dpia_training_eq_*()`, `dpia_training_end()`, `dpia_training_abort()`, `dpia_perform_link_training()`. Local enums model USB4 message types/stages. `DPIA_CLK_SYNC_DELAY` and `DPIA_DEBUG_EXTENDED_AUX_RD_INTERVAL_US` shape wait behavior.
- Dependencies: combines classic DP helpers with DMUB/USB4 plumbing (`dm_helpers_dmub_set_config_sync`, `dc_process_dmub_dpia_set_tps_notification`, `link_dp_dpia.h`, `dc_dmub_srv.h`).
- Integration/risk/study notes: this file is effectively a protocol bridge between DP training semantics and tunneled USB4 control messages. It assumes the first hop (DPTX-to-DPIA) succeeds differently depending on LTTPR mode, and it must clean up both DPCD state and tunneling state on abort. Good study focus is the distinction between transparent mode (driver mostly writes DPCD) and non-transparent mode (driver actively coordinates each hop with `SET_CONFIG`).

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.h`
- Purpose: public API for DPIA link training and related helpers.
- Key symbols/config: `DPIA_CLK_SYNC_DELAY` = 16000 us; exposes `dpia_perform_link_training()`, `dpia_training_abort()`, `dpia_get_eq_aux_rd_interval()`, `dpia_set_tps_notification()`.
- Dependencies: shared types via `link_dp_training.h`.
- Integration/risk/study notes: the header makes clear DPIA training is a separate training backend rather than just a flag inside standard DP training.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.c`
- Purpose: vendor-specific 8b/10b training flow for a special retimer that requires fixed VS/PE interception and private sideband commands.
- Key symbols: `dp_fixed_vs_pe_read_lane_adjust()`, `dp_fixed_vs_pe_set_retimer_lane_settings()`, `dp_perform_fixed_vs_pe_training_sequence()`, plus the internal non-transparent variant. Numerous hard-coded vendor command byte sequences drive the retimer.
- Dependencies: reuses standard 8b/10b CR/EQ helpers for some paths, but also talks directly to the retimer through `link_configure_fixed_vs_pe_retimer()` / `link_query_fixed_vs_pe_retimer()` from `link_ddc.h`.
- Integration/risk/study notes: this is intentionally isolated because the protocol is non-standard. Risks are high: magic register writes, link-rate toggle workarounds, OUI-dependent behavior, and timing-sensitive retries. It is a good example of AMD DC encapsulating board-specific interop hacks outside the normal DP training file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.h`
- Purpose: declaration surface for the fixed-VS/PE retimer training path and vendor lane-setting helpers.
- Key symbols: `dp_perform_fixed_vs_pe_training_sequence()`, `dp_fixed_vs_pe_set_retimer_lane_settings()`, `dp_fixed_vs_pe_read_lane_adjust()`.
- Dependencies: includes common training types.
- Integration/risk/study notes: the dedicated header reinforces that this retimer logic is a separately selectable backend, not a small variation of the default flow.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.c`
- Purpose: low-level DPCD read/write wrapper with partition-aware transaction splitting and mandatory-block read extension.
- Key symbols/config: `core_link_read_dpcd()`, `core_link_write_dpcd()`, `mandatory_dpcd_partitions[]`, `mandatory_dpcd_blocks[]`, `dpcd_get_next_partition_size()`, `dpcd_extend_address_range()`, `dpcd_reduce_address_range()`.
- Dependencies: transport is delegated to `dm_helpers_dp_read_dpcd()` / `dm_helpers_dp_write_dpcd()`. Address constants come from DRM DP headers and local `dpcd_defs.h`.
- Integration/risk/study notes: this file is foundational for all higher-level link code. The partition table is security/ABI-sensitive because it decides which addresses can share one AUX transaction; the comments explicitly require total coverage and no overlaps. The block-extension logic allocates temporary buffers with `kcalloc`, so caller-visible reads may involve hidden range growth.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.h`
- Purpose: declares the core DPCD access wrappers used by the link stack.
- Key symbols: `core_link_read_dpcd()`, `core_link_write_dpcd()`.
- Dependencies: `link_service.h`, `dpcd_defs.h`.
- Integration/risk/study notes: tiny API surface, but it is the abstraction boundary all protocol files above rely on for partition-safe DPCD access.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.c`
- Purpose: large eDP control module covering panel mode selection, AUX backlight control, ILR optimization checks, power sequencing, PSR setup, Replay setup, ALPM, ASSR, and panel readiness waits.
- Key symbols: `dp_get_panel_mode()` / `dp_set_panel_mode()`, `edp_set_backlight_level_nits()`, `edp_get_backlight_level_nits()`, `edp_set_panel_power()`, `edp_setup_psr()`, `edp_setup_freesync_replay()`, `edp_set_psr_allow_active()`, `edp_set_replay_allow_active()`, `edp_receiver_ready_T7/T9()`, `edp_set_panel_assr()`.
- Dependencies: extremely broad; uses DPCD access, capability helpers, hardware service callbacks (`hwss`), DMUB PSR/Replay services, ABM/panel control, timing/bandwidth helpers, and PSP/DMUB command paths.
- Integration/risk/study notes: this is a policy-heavy integration point between link code and platform firmware/hardware services. Many paths branch on panel capabilities (`panel_luminance_control`, OLED, PSR version, Replay support, DMUB caps), so correctness depends on capability probing done elsewhere. Timing functions model spec-defined T7/T9/T12 waits; AUX backlight and ASSR handling are especially interop-sensitive.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_edp_panel_control.h`
- Purpose: public API for eDP panel features and sequencing.
- Key symbols: broad declaration set for panel mode, backlight, PSR, Replay, ILR, ALPM, readiness waits, power control, and ASSR.
- Dependencies: shared link types via `link_service.h`.
- Integration/risk/study notes: the breadth of declarations reflects that eDP-specific behavior is centralized in one module rather than split across PSR/backlight/power submodules.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.c`
- Purpose: basic HPD management: query state, enable/disable HPD, configure HPD filters, and resolve GPIO/IRQ-backed HPD line identifiers.
- Key symbols: `link_get_hpd_state()`, `link_enable_hpd()`, `link_disable_hpd()`, `link_enable_hpd_filter()`, `program_hpd_filter()`, `link_get_hpd_gpio()`, `get_hpd_line()`.
- Dependencies: mainly `link_enc` virtual methods and BIOS/GPIO services (`get_hpd_info`, `get_gpio_pin_info`, `dal_gpio_service_create_irq`).
- Integration/risk/study notes: filter timing differs by signal type; DP gets short connect delay, HDMI/DVI much longer. `get_hpd_line()` conditionally uses GPIO path only up to `DCN_VERSION_4_01`, hinting newer hardware prefers encoder-based routing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.h`
- Purpose: declarations for HPD wrappers and filter helpers.
- Key symbols: `program_hpd_filter()`, `dpia_query_hpd_status()`, `link_get_hpd_state()`, `link_enable_hpd_filter()`, `get_hpd_line()`.
- Dependencies: `link_service.h`.
- Integration/risk/study notes: note that `dpia_query_hpd_status()` is declared here but not defined in the provided subset, so HPD handling spans files outside this prompt.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/Makefile`
- Purpose: adds MMHUBBUB generation-specific object files into `AMD_DISPLAY_FILES`.
- Key symbols/config: conditionally builds DCN20/DCN32/DCN35 under `CONFIG_DRM_AMD_DC_FP`; DCN42 is appended unconditionally in this file.
- Dependencies: relies on `AMDDALPATH` and higher-level build logic that consumes `AMD_DISPLAY_FILES`.
- Integration/risk/study notes: build selection is per-display-generation. The unconditional DCN42 stanza stands out versus the FP-guarded older generations, which may reflect new baseline support or simply this subset’s current Kbuild policy.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.c`
- Purpose: DCN2.0 implementation of MCIF writeback/MMHUBBUB programming for display writeback buffers, arbitration, interrupts, and frame dumps.
- Key symbols: `mmhubbub2_config_mcif_buf()`, `mmhubbub2_config_mcif_arb()`, `mmhubbub2_config_mcif_irq()`, `mmhubbub2_enable_mcif()`, `mmhubbub2_disable_mcif()`, `mcifwb2_dump_frame()`, `dcn20_mmhubbub_construct()`.
- Dependencies: register programming helpers/macros plus `mcif_wb` abstraction. Address packing uses `MCIF_ADDR`/`MCIF_ADDR_HIGH`.
- Integration/risk/study notes: this is hardware-near code; pitches and sizes are expected to be 256-byte aligned, and warmup pitch defaults are encoded in comments. The dump path memcpy’s raw planes after SW locking buffers, so it is a diagnostic interface coupled to buffer layout assumptions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.h`
- Purpose: DCN2.0 MMHUBBUB register/mask/shift schema plus constructor and helper declarations.
- Key symbols/config: large register list macros (`MCIF_WB_COMMON_REG_LIST_DCN2_0`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN2_0`, `MCIF_WB_REG_FIELD_LIST_DCN2_0`), `struct dcn20_mmhubbub`, `TO_DCN20_MMHUBBUB`.
- Dependencies: the macro lists are consumed by ASIC-specific register tables elsewhere; this header depends on `mcif_wb` base types.
- Integration/risk/study notes: mostly ABI/configuration metadata. Accuracy of field lists is critical because all `.c` register access is generated through these masks and shifts.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.c`
- Purpose: DCN3.2 MMHUBBUB variant, extending the writeback interface with a warmup engine and updated arbitration programming.
- Key symbols: `mmhubbub32_warmup_mcif()`, `mmhubbub32_config_mcif_buf()`, `mmhubbub32_config_mcif_arb()`, `dcn32_mmhubbub_construct()`.
- Dependencies: reuses DCN2.0 helpers for enable/disable/IRQ/dump, but switches to `dcn30_mmhubbub` container/layout.
- Integration/risk/study notes: warmup programs a memory walk and waits for a software interrupt bit; any incorrect region size or increment would affect prefetch behavior rather than visible link state. Arbitration comments show changed slice sizes relative to DCN2.0.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`
- Purpose: DCN3.2 register/mask definitions for MMHUBBUB, including warmup-related registers.
- Key symbols/config: `MCIF_WB_COMMON_REG_LIST_DCN32`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN32`, constructor prototype.
- Dependencies: builds on both `dcn20_mmhubbub.h` and `dcn30_mmhubbub.h`.
- Integration/risk/study notes: this header is the generation bridge where older MCIF concepts meet newer MMHUBBUB warmup controls.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.c`
- Purpose: thin DCN3.5 specialization layer over DCN3.2, adding control of MMHUBBUB fine-grain clock gating.
- Key symbols: `dcn35_mmhubbub_construct()`, `dcn35_mmhubbub_set_fgcg()`.
- Dependencies: reuses DCN3.2 constructor and register programming style.
- Integration/risk/study notes: minimal code, but it exposes a new power/perf tuning bit (`MMHUBBUB_FGCG_REP_DIS`). This is a typical pattern where later generations mostly inherit prior behavior and add small clock/power knobs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.h`
- Purpose: DCN3.5 register-extension header for MMHUBBUB clock-control fields.
- Key symbols/config: `MCIF_WB_REG_VARIABLE_LIST_DCN3_5`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN3_5`, `struct dcn35_mmhubbub_*`, `dcn35_mmhubbub_set_fgcg()`.
- Dependencies: extends DCN3.2 metadata.
- Integration/risk/study notes: only the clock-control register is added, showing the hardware programming interface is otherwise compatible with the earlier generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.c`
- Purpose: DCN4.2 specialization containing only FGCG control.
- Key symbols: `dcn42_mmhubbub_set_fgcg()`.
- Dependencies: includes DCN3.5 register layout and uses the same `MMHUBBUB_CLOCK_CNTL` field.
- Integration/risk/study notes: this file is effectively a forward-compatible alias of the DCN3.5 FGCG operation. The very small diff suggests most DCN4.2 MMHUBBUB behavior is inherited outside this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn42/dcn42_mmhubbub.h`
- Purpose: declaration header for the DCN4.2 MMHUBBUB FGCG helper.
- Key symbols: `dcn42_mmhubbub_set_fgcg()`.
- Dependencies: includes both DCN3.2 and DCN3.5 MMHUBBUB headers.
- Integration/risk/study notes: another minimal generation hook; the interesting behavior is in reused lower-generation code, not here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/Makefile`
- Purpose: builds MPC generation-specific objects into `AMD_DISPLAY_FILES`.
- Key symbols/config: DCN10/DCN20/DCN30/DCN32/DCN401/DCN42 object lists, all guarded by `CONFIG_DRM_AMD_DC_FP`.
- Dependencies: same build-variable pattern as other AMD DC subdirectories.
- Integration/risk/study notes: MPC is structured as per-generation implementations behind a shared abstraction, so build selection mirrors ASIC family support.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.c`
- Purpose: baseline DCN1.0 Multi-Plane Compositor implementation for MPCC tree management, plane insertion/removal, blending, stereo mix, background color, cursor locking, and state reconstruction from hardware.
- Key symbols: `mpc1_insert_plane()`, `mpc1_remove_mpcc()`, `mpc1_mpc_init()`, `mpc1_init_mpcc_list_from_hw()`, `mpc1_update_stereo_mix()`, `mpc1_set_bg_color()`, `mpc1_read_mpcc_state()`, `dcn10_mpc_construct()`.
- Dependencies: register access macros plus shared `mpc`/`mpcc` abstractions. Tree operations rely on linked `mpcc_bot` pointers synchronized with hardware mux registers.
- Integration/risk/study notes: this is the core MPC topology manager. Risks are mostly structural: the code defensively checks against circular linked lists, and hardware/software state must remain in sync when inserting or removing nodes. This file establishes behavior later generations extend rather than replace.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.h`
- Purpose: DCN1.0 MPC register schema and public helper declarations.
- Key symbols/config: register list macros for MPCC and output mux registers, `struct dcn10_mpc`, `TO_DCN10_MPC`, and declarations for the `mpc1_*` helper family.
- Dependencies: includes shared `mpc.h`.
- Integration/risk/study notes: important as register ABI metadata and as the place where reusable DCN1.0 helpers are surfaced for later generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c`
- Purpose: DCN2.0 MPC implementation that extends DCN1.0 with richer blending controls, output denorm/clamp, output CSC, output gamma/OGAM programming, and stricter idle-state handling.
- Key symbols: `mpc2_update_blending()`, `mpc2_set_denorm()`, `mpc2_set_denorm_clamp()`, `mpc2_set_output_csc()`, `mpc2_set_ocsc_default()`, `mpc2_set_output_gamma()`, OGAM helpers (`mpc20_power_on_ogam_lut`, `mpc20_configure_ogam_lut`, `mpc20_program_ogam_pwl`), `dcn20_mpc_construct()`.
- Dependencies: reuses DCN1.0 tree-management helpers, adds color-management helpers from `dcn10_cm_common.h`, and depends on `dc->debug` / `work_arounds` for gamma workaround handling (`dedcn20_305_wa`).
- Integration/risk/study notes: this file is where MPC becomes color-pipeline aware. Double-buffered CSC/OGAM updates are frame-boundary sensitive; the code explicitly toggles coefficient banks and LUT RAM A/B. Good study focus is how generation layering works: topology stays mostly inherited from DCN1.0, while color and state semantics are upgraded here.
