## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.h`
- Purpose: DCN3.0 HUBBUB interface header. It extends earlier `dcn21_hubbub.h` definitions with DCN30 register lists, mask/shift lists, and public function declarations used by later ASIC variants.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN30` adds fractional urgent bandwidth and `REFCYC_PER_TRIP_TO_MEMORY_{A..D}` registers; `HUBBUB_MASK_SH_LIST_DCN30` maps those plus VM aperture/fault fields and watermark fields. `HUBBUB_REG_LIST_DCN3AG`/`HUBBUB_MASK_SH_LIST_DCN3AG` currently alias DCN21 lists.
- Dependencies: pulls inherited HUBBUB types/macros from `dcn21/dcn21_hubbub.h`; declared APIs depend on core structs like `dcn20_hubbub`, `hubbub`, `dc_context`, `dcn_hubbub_phys_addr_config`, `dc_dcc_surface_param`, `dc_surface_dcc_cap`.
- Integration role: this is the common base contract for DCN30-era implementations such as DCN301/31/32/35, especially for construction, watermark programming, DCC capability evaluation, VM setup, and register-state dumps.
- Risks/study notes: most behavior is macro-driven register plumbing, so correctness depends on exact register-field tables supplied elsewhere. This header also signals the transition from plain urgency/stutter handling toward richer VM fault and bandwidth-control programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.c`
- Purpose: minimal DCN301 constructor/dispatch file. It does not implement new algorithms; it selects an operation table by composing older DCN2.x/DCN3.0 helpers.
- Important symbols/configuration: `hubbub301_funcs` binds mostly inherited functions (`hubbub2_*`, `hubbub21_*`, `hubbub3_*`, `hubbub1_*`). `hubbub301_construct()` installs ctx/register tables, sets `debug_test_index_pstate = 0xB`, and hard-codes `detile_buf_size = 184 * 1024`.
- Dependencies: includes `dcn301_hubbub.h`, `dm_services.h`, `reg_helper.h`; relies heavily on external helpers rather than local code.
- Integration role: variant-specific glue layer for DCN301 ASICs, mainly choosing which inherited HUBBUB behaviors are valid.
- Risks/study notes: duplicated `REG`/`CTX`/`FN` macro blocks are visible hygiene debt but functionally inert here. The detile buffer size constant is a key tuning input for DCC/request sizing in inherited logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn301/dcn301_hubbub.h`
- Purpose: DCN301-specific register/mask declaration header layered on DCN30.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN301` appends `HUBBUB_HVM_REG_LIST()` to the DCN30 register set. `HUBBUB_MASK_SH_LIST_DCN301` adds HOSTVM/rIOMMU and HVM clock/power fields (`HOSTVM_INIT_REQ`, `HOSTVM_PREFETCH_REQ`, `RIOMMU_ACTIVE`, `HOSTVM_PREFETCH_DONE`, etc.).
- Dependencies: includes `dcn30/dcn30_hubbub.h`, so it inherits all DCN30 register and function declarations.
- Integration role: enables DCN301 builds to describe additional host-VM register programming used by shared initialization code.
- Risks/study notes: almost entirely declarative; the main thing to track is that DCN301 introduces HVM-facing fields without adding its own functional implementation beyond construction.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.c`
- Purpose: first substantial DCN3.1 HUBBUB implementation. It adds CRB/DET/COMPBUF sizing, full watermark programming, DCC capability calculation, DCHUB VM setup, reference clock discovery, pstate verification, and init hooks.
- Important symbols/configuration: `DCN31_CRB_SEGMENT_SIZE_KB = 64`; `dcn31_init_crb()`, `dcn31_program_det_size()`, `dcn31_program_compbuf_size()` manage return-buffer partitioning; `convert_and_clamp()` converts ns to refclk cycles; `hubbub31_program_*_watermarks()` update A/B/C/D watermark banks; `hubbub31_get_dcc_compression_cap()` derives DCC modes from format, swizzle, scan direction, and detile-buffer limits; `hubbub31_init_dchub_sys_ctx()` programs FB/AGP apertures and VMID 0/15; `hubbub31_verify_allow_pstate_change_high()` probes a debug register and can force pstate allow to avoid hangs.
- Dependencies: depends on DCN30 base APIs plus many inherited helpers (`hubbub2_*`, `hubbub21_*`, `hubbub1_*`, `dcn20_vmid_setup`, `dcn21_dchvm_init`). Uses debug flags from `hubbub->ctx->dc->debug`.
- Integration role: this file defines the operational template later reused by DCN32/35/42, especially for buffer segmentation, watermark sequencing, and DCC capability logic.
- Risks/study notes: watermark updates intentionally defer lowers unless `safe_to_lower` is true, so callers must respect a two-phase update model. Visible bug risk: in `hubbub31_program_pstate_watermarks()`, the B-state “lower pending” path sets `wm_pending = false` rather than `true`, unlike other states. The pstate-force recovery path trades correctness for hang avoidance and is worth tracing in bring-up/debug scenarios.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.h`
- Purpose: DCN31 declaration header for extra registers, field mappings, and constructor/init APIs.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN31` extends DCN30 with HVM, DET, COMPBUF, SDPIF, clock control, mem power, and Z8 watermark registers. `HUBBUB_MASK_SH_LIST_DCN31` maps all fields needed by the DCN31 implementation, including `DET*_SIZE(_CURRENT)`, `COMPBUF_SIZE(_CURRENT)`, `CONFIG_ERROR`, `SDPIF_PORT_CONTROL`, and Z8 stutter fields.
- Dependencies: includes `dcn21/dcn21_hubbub.h`, but the macros explicitly build on DCN30 register conventions.
- Integration role: supplies the register descriptors consumed by `hubbub31_construct()` and later DCN31-derived variants.
- Risks/study notes: this header shows DCN31’s broadened control surface: CRB partitioning, host VM, VM faults, and Z8 stutter are all first-class register groups.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.c`
- Purpose: DCN3.2 HUBBUB specialization. It keeps the DCN31 CRB model but adds request-rate limiting, USR retraining watermarks, separate UCLK/FCLK pstate watermarks, MALL state query, and ASIC-specific stutter/SDP handling.
- Important symbols/configuration: `DCN32_CRB_SEGMENT_SIZE_KB = 64`; `hubbub32_set_request_limit()` derives `SDPIF_REQUEST_RATE_LIMIT`; `hubbub32_program_usr_watermarks()` and `hubbub32_force_usr_retraining_allow()` expose new retraining controls; `hubbub32_program_pstate_watermarks()` splits UCLK and FCLK watermark registers; `hubbub32_init_watermarks()` clones set A into B/C/D; `hubbub32_wm_read_state()` reads back urgency, SR, UCLK, FCLK, and USR banks; `hubbub32_get_mall_en()` reports MALL usage from arbiter bits.
- Dependencies: reuses many DCN30/DCN31 helpers (`hubbub3_*`, `hubbub2_*`, `hubbub1_*`) and consults ASIC revision helpers from `dal_asic_id.h`.
- Integration role: serves as the base for later DCN35/401/42 work by formalizing modern watermark families and SDPIF coordination during watermark transitions.
- Risks/study notes: `disable_stutter_for_wm_program` introduces a sequencing dependency: some ASICs require temporarily giving SDP control to DF and disabling self-refresh before raising watermarks. `convert_and_clamp()` silently clamps instead of asserting, unlike DCN31, which changes failure visibility.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.h`
- Purpose: DCN32 register-field declaration header matching the new implementation surface.
- Important symbols/configuration: `HUBBUB_MASK_SH_LIST_DCN32` adds global timer enable/reset, watermark change control, arbiter DF outstanding thresholds, USR retraining control/watermarks, UCLK/FCLK pstate watermark fields, SDPIF rate limiting, and MALL status fields.
- Dependencies: includes `dcn21/dcn21_hubbub.h`; function prototypes expose the new DCN32-only helpers for urgent/stutter/pstate/usr programming, DET/COMPBUF programming, request limiting, MALL query, and initialization.
- Integration role: this is the schema that lets the DCN32 code bind register accessors to the generic HUBBUB ops table.
- Risks/study notes: there is no explicit `HUBBUB_REG_LIST_DCN32` here, so the visible specialization is mostly through mask/shift expansion and function entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.c`
- Purpose: DCN3.5 refinement over DCN32/31, mainly adding Z8 watermark handling, fine-grain clock gating control, DCHVM bring-up, and slightly different request/arbiter programming.
- Important symbols/configuration: `DCN35_CRB_SEGMENT_SIZE_KB = 64`; `hubbub35_program_stutter_z8_watermarks()` explicitly programs `*_Z8_*` enter/exit banks; `hubbub35_get_dchub_ref_freq()` self-recovers by enabling the global timer if disabled; `hubbub35_program_watermarks()` reuses DCN32 watermark writers, then sets `ARB_SAT_LEVEL`, `ARB_MIN_REQ_OUTSTAND_COMMIT_THRESHOLD`, and host-VM QoS threshold; `hubbub35_init()` configures FGCG, SDPIF, outstanding requests, and clears `watermarks.a.cstate_pstate`; `dcn35_dchvm_init()` sequences HOSTVM/rIOMMU init, prefetch, and gating changes.
- Dependencies: layers on DCN30/31/32 helpers and uses `hubbub32_force_usr_retraining_allow()`, `dcn32_program_det_size()`, `hubbub32_force_wm_propagate_to_pipes()`.
- Integration role: bridges DCN32-era watermark logic with newer host-VM and Z8/deeper-power-state behavior, and is directly reused by DCN42 for several ops.
- Risks/study notes: DCHVM init is hardware-sequencing sensitive and depends on polling `RIOMMU_ACTIVE`/`HOSTVM_PREFETCH_DONE`. `hubbub35_get_dchub_ref_freq()` mutates hardware on an error path, which is helpful for bring-up but can obscure original failure conditions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.h`
- Purpose: DCN35 register and API declaration header.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN35` is a large explicit register inventory covering urgency/stutter/pstate/usr/Z8, host VM, QoS force, CRB controls, and clocking. `HUBBUB_MASK_SH_LIST_DCN35` extends DCN32 masks with DCHVM fields, FGCG bit `DCHUBBUB_FGCG_REP_DIS`, Z8 banks, legacy deep-sleep mode, host VM QoS threshold, and commit-threshold fields.
- Dependencies: includes `dcn32/dcn32_hubbub.h` and publishes DCN35-specific init/read/program helpers.
- Integration role: provides the register map needed for the fuller DCN35 implementation and later reuse by DCN42-like variants.
- Risks/study notes: the register list visibly repeats some entries (`DCHUBBUB_COMPBUF_CTRL`, `COMPBUF_RESERVED_SPACE`, `DCHUBBUB_DEBUG_CTRL_0`, `DCHUBBUB_CLOCK_CNTL`), which is probably harmless macro duplication but worth checking if register-table generation assumes uniqueness.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.c`
- Purpose: DCN4.01 HUBBUB implementation. This is a larger architectural shift: watermarks use a `dcn4x` layout, only A/B sets are programmed for many paths, DCC logic moves to Addr3/swizzle-aware plane0/plane1 handling, and DET/COMPBUF programming becomes segment-based.
- Important symbols/configuration: `dcn401_init_crb()` reads current DET/COMPBUF segments and only reserves 64B compbuf space; `hubbub401_program_*_watermarks()` program urgency/stutter/pstate/usr with raw values rather than ns-to-refclk conversion; `hubbub401_get_dcc_compression_cap()` supports dual-plane formats and per-plane DCC controls using `hubbub401_det_request_size()`; `dcn401_program_det_segments()`, `dcn401_program_compbuf_segments()`, `dcn401_wait_for_det_update()` operate directly in segments; `dcn401_program_arbiter()` updates timeout and `DCHUBBUB_HW_DEBUG` bit 5 according to DML2 arbiter input.
- Dependencies: still reuses generic helpers for VM init, read-state, self-refresh, request limit, and usr-force; introduces dependency on `struct dml2_display_arb_regs` and new function pointers like `dcc_support_swizzle_addr3`.
- Integration role: this file is the visible migration point from older DCN3.x abstractions to DCN4.x-specific watermark/DCC models and DML2 arbiter programming.
- Risks/study notes: DCC capability code is complex and strongly data-dependent; it clamps effective plane dimensions and adjusts dual-plane swath math for P010 packing. Watermark init/readback only handle A/B sets, reflecting a narrower DCN4.01 bank model than DCN3.x/DCN4.2.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.h`
- Purpose: DCN4.01 declaration header for constants, mask tables, and DCN4.01-specific APIs.
- Important symbols/configuration: defines `DCN4_01_CRB_SIZE_KB 1344`, `DCN4_01_DEFAULT_DET_SIZE 320`, `DCN4_01_CRB_SEGMENT_SIZE_KB 64`. `HUBBUB_MASK_SH_LIST_DCN4_01` maps the expanded A/B-only DCN4.01 watermark banks, watermark1/2/3 stutter registers, meta-trip registers, timeout-detection controls, HW debug bits, and raw overflow/status bits.
- Dependencies: includes `dcn32/dcn32_hubbub.h`; exposes prototypes for DCC swizzle/pixel-format helpers, segment-based DET/COMPBUF programming, arbiter programming, and construction.
- Integration role: this header defines the register access surface required by the DCN401 implementation and highlights its divergence from DCN3.x.
- Risks/study notes: the mask list exposes many low-level debug/timeout fields not used everywhere in the C file, suggesting broader hardware support than this subset currently exercises.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.c`
- Purpose: DCN4.2 HUBBUB implementation. It blends DCN35/401 pieces but restores full A/B/C/D watermark-bank programming and simplifies some behaviors for the new hardware.
- Important symbols/configuration: `DCN42_CRB_SEGMENT_SIZE_KB = 64`; local `hubbub42_program_*_watermarks()` update all four `dcn4x` banks for urgency, stutter, pstate, usr, and Z8; `hubbub42_allow_self_refresh_control()` changes semantics by forcing `ALLOW_SELF_REFRESH_FORCE_ENABLE = !allow`; `hubbub42_program_watermarks()` handles stutter-for-WM-program sequencing, sets arbiter saturation/outstanding/QoS thresholds, and restores SDP control; `hubbub42_set_request_limit()` currently hard-codes `96`; `dcn42_program_arbiter()` intentionally skips the DCN401 pstate-stall-threshold write because firmware handles it.
- Dependencies: reuses DCN35 readback/refclk/DCHVM helpers and DCN401 CRB/segment helpers; keeps DCN3-era DCC helpers (`hubbub3_dcc_support_swizzle`, `hubbub3_get_dcc_compression_cap`) rather than DCN401 Addr3-specific ones.
- Integration role: acts as a hybrid generation: DCN4-style segment/arbiter plumbing plus DCN3.x-style DCC path and DCN35-style watermark read/init.
- Risks/study notes: the hard-coded request limit is an obvious placeholder/tuning risk. Because `allow_self_refresh_control` semantics differ from `hubbub1_allow_self_refresh_control`, callers must use the vtable correctly. This file also shows “401 delta” comments, so studying diffs against DCN401 is the fastest way to understand intended hardware changes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h`
- Purpose: DCN4.2 declaration header for register lists, mask tables, and constructor.
- Important symbols/configuration: defines `DCN42_CRB_SIZE_KB 1792`, `DCN42_DEFAULT_DET_SIZE 320`, `DCN42_CRB_SEGMENT_SIZE_KB 64`. `HUBBUB_REG_LIST_DCN42` enumerates a broad DCN4.2 register set including A/B/C/D urgency/stutter/pstate/usr/Z8 banks and DCHVM. `HUBBUB_MASK_SH_LIST_DCN4_2` extends DCN32 masks with DCN35/401/42-specific bits such as deep-sleep force control and `URGENT_ZERO_SIZE_REQ_EN`.
- Dependencies: includes `dcn32/dcn32_hubbub.h`; the implementation then mixes in helpers from dcn31/32/35/401.
- Integration role: hardware-description layer for the DCN42 ops table and constructor.
- Risks/study notes: the mask list is very large and includes repeated groups inherited from older generations, so auditing field coverage versus actual C usage is worthwhile when debugging register-table mismatches.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/Makefile`
- Purpose: build integration for the `hubp` subcomponent, not HUBBUB itself. It conditionally adds per-generation HUBP object files into the AMD display build.
- Important symbols/configuration: guarded by `CONFIG_DRM_AMD_DC_FP`; defines one variable block per generation (`HUBP_DCN10`, `HUBP_DCN20`, …, `HUBP_DCN42`) and appends each object path into `AMD_DISPLAY_FILES` via `$(AMDDALPATH)/dc/hubp/...`.
- Dependencies: depends on the kernel build environment providing `AMDDALPATH`, `AMD_DISPLAY_FILES`, and the feature config symbol.
- Integration role: confirms that parallel HUBP support exists for the same ASIC families seen in HUBBUB (`dcn30`, `dcn31`, `dcn32`, `dcn35`, `dcn401`, `dcn42`), which helps place the HUBBUB files inside the larger display IP build matrix.
- Risks/study notes: this file is purely declarative build wiring. It shows generation coverage and naming conventions but says nothing about source-level dependency order beyond object inclusion.
