## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`
- Purpose: DCN 3.0.1/Vangogh resource-pool bring-up. It defines register tables, capability defaults, per-block constructors/destructors, bandwidth hooks, and the top-level `dcn301_create_resource_pool()`.
- Important symbols/configuration: `res_cap_dcn301` fixes the hardware model at 4 pipes/OPPs/stream encoders, 4 PLLs, 3 DSCs, 1 DWB, 16 VMIDs; `debug_defaults_drv` disables several power/PP-lib paths and enables DMUB command tables; `config_defaults.enable_legacy_fast_update = true`; `plane_cap` enables ARGB/NV12/FP16/P010 and large scaling ratios.
- Dependencies: heavily reuses DCN2/DCN3 common blocks (`dpp3_construct`, `hubp3_construct`, `dcn20_opp_construct`, `dsc2_construct`, `resource_construct`), DMUB ABM, VBIOS callbacks, SMU watermark programming, DML/FPU helpers (`dcn301_fpu_*`), and IRQ/DCCG/HUBBUB implementations specialized for DCN301.
- Integration role: `dcn301_resource_construct()` wires BIOS scratch regs, clock sources, DCCG, IRQ service, hubbub, DIO, per-pipe HUBP/DPP/OPP/OTG objects, ABM, MPC, DSC, DWB/MMHUBBUB, AUX/I2C, then delegates generic audio/stream encoder creation through `resource_construct()`. It also patches the shared DML IP/SOC boxes and sets watermark ranges via SMU.
- Risks: extensive hardcoded caps and chip-specific conditionals (`DEVICE_ID_VGH_1435`, Vangogh-only bounding-box check); manual cleanup is error-prone; `dal_irq_service_destroy()` is called inside a per-pipe loop in teardown; the code mutates global `dcn3_01_ip`/`dcn3_01_soc`, so initialization order and reuse matter.
- Study notes: the fused-pipe handling (`read_pipe_fuses()`, `j` compacted pipe index) is central to understanding how logical pipes map onto physical instances. Compare this file with DCN302/303 for the non-HPO generation baseline.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.h`
- Purpose: small public interface for the DCN301 resource pool.
- Important symbols/configuration: exports `dcn3_01_ip` and `dcn3_01_soc` DML globals, defines wrapper struct `dcn301_resource_pool { struct resource_pool base; }`, and declares `dcn301_create_resource_pool()`.
- Dependencies/integration: consumers include this header to construct a DCN301 pool and to access the shared DML bounding-box/IP data used by FPU bandwidth code.
- Risks/study notes: the header exposes mutable global tuning state rather than opaque accessors, which tightly couples callers to DML internals.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`
- Purpose: DCN 3.0.2 resource-pool implementation for the Dimgrey Cavefish family, structurally similar to DCN301 but scaled to 5 display pipes and with PSR/OEM-I2C support.
- Important symbols/configuration: `res_cap_dcn302` sets 5 TG/OPP/DPP/stream encoders/DSCs and 16 VMIDs; `debug_defaults_drv` keeps PP-lib WM range enabled; `panel_config_defaults` enables PSR by default; `dc->caps` adds MALL sizing, `max_v_total`, and `vtotal_limited_by_fp2`.
- Dependencies: DCN30/20 constructors for most blocks, `dmub_psr_create()`, `link_service` for OEM DDC creation, DML/FPU hooks via `dcn302_fpu_*`, and `dal_irq_service_dcn302_create()`.
- Integration role: `dcn302_resource_construct()` assembles the whole pool, installs `dcn302_res_pool_funcs`, initializes the DML instance from `dcn3_02_soc`/`dcn3_02_ip`, and optionally creates `pool->oem_device` from VBIOS OEM I2C metadata.
- Risks: teardown has the same repeated-manual-free pattern and destroys IRQs inside a per-pipe loop; shared global DML state is patched in place; there is visible comment drift (`num_3dluts` comment says `//3` while `res_cap_dcn302.num_mpc_3dlut` is `2`), so comments are not fully trustworthy.
- Study notes: this is a good reference for the “mid-size” DCN3 resource recipe before HPO/Replay features appear in DCN31.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.h`
- Purpose: public declarations for DCN302 resource construction and bandwidth-box update.
- Important symbols/configuration: exports `dcn3_02_ip`, `dcn3_02_soc`, `dcn302_create_resource_pool()`, and `dcn302_update_bw_bounding_box()`.
- Dependencies/integration: the exported update function is part of the bandwidth-management path; the globals are the DML IP/SOC inputs used by that path.
- Risks/study notes: like DCN301, the header exposes global DML state directly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c`
- Purpose: DCN 3.0.3/Beige Goby resource-pool implementation, essentially a reduced 2-pipe variant of the DCN302 design.
- Important symbols/configuration: `res_cap_dcn303` trims the model to 2 TG/OPP/DPP/audio/stream encoders, 1 MPC 3D LUT, 2 DSCs; `debug_defaults_drv.pipe_split_policy = MPC_SPLIT_AVOID`; `dc->config.dc_mode_clk_limit_support = true`; panel defaults again enable PSR.
- Dependencies: same DCN30/DCN20 object constructors, `dmub_psr_create()`, `link_service` OEM DDC support, DML/FPU update hook `dcn303_fpu_update_bw_bounding_box()`, and `dal_irq_service_dcn303_create()`.
- Integration role: `dcn303_resource_construct()` creates a minimal DCN3 pipeline, builds DML state from `dcn3_03_soc`/`dcn3_03_ip`, then hands off generic resource creation to `resource_construct()`.
- Risks: teardown repeats the same IRQ-destroy-in-loop pattern; `init_soc_bounding_box()` logs `"/n"` instead of `"\n"`; the visible `link_regs()` omits the `DPCS_DCN2_REG_LIST(id)` that DCN302 includes while `le_shift/le_mask` still carry DPCS fields, so the register-table shape deserves scrutiny.
- Study notes: this file is useful for identifying which parts of the larger DCN302 flow are truly mandatory versus just scaled by pipe count.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.h`
- Purpose: lightweight public header for DCN303 resource construction and bounding-box update.
- Important symbols/configuration: exports `dcn3_03_ip`, `dcn3_03_soc`, `dcn303_create_resource_pool()`, and `dcn303_update_bw_bounding_box()`.
- Dependencies/integration: tied directly to DML-based bandwidth code and the DC core’s resource-pool factory.
- Risks/study notes: same tight coupling to shared mutable DML globals as the earlier headers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- Purpose: DCN 3.1 resource-pool implementation for Yellow Carp-era APUs. This is the first file here that adds HPO DP encoders, APG blocks, Replay, richer bandwidth policy, and encoder-switch support.
- Important symbols/configuration: `res_cap_dcn31` adds `num_dig_link_enc`, HPO DP stream/link encoder counts, 5 PLLs, and Replay/PSR-capable plumbing; `debug_defaults_drv` enables pstate/zstate-related behavior and low-power knobs; `panel_config_defaults` adds ILR optimization; `dcn31_res_pool_funcs` overrides bandwidth validation, DML pipe population, writeback, MCIF arbitration, encoder assignment, encoder switching, and DET-buffer reporting.
- Dependencies: many DCN31-specific blocks (`hubbub31_construct`, `hubp31_construct`, `dcn31_*_construct`, HPO DP encoders), DCN30/DCN20 common logic, DMUB PSR/Replay, link-encoder assignment helpers, and FPU-driven DML/bandwidth helpers.
- Integration role: `dcn31_resource_construct()` configures clocks, DCCG, IRQs, hubbub, DIO, per-pipe blocks, PSR, Replay, ABM, MPC/DSC, AUX/I2C, USB4 DPIA count, then calls generic `resource_construct()`. `dcn31_validate_bandwidth()` and `dcn31_populate_dml_pipes_from_context()` inject DCN31-specific DML policy such as hostvm/gpuvm flags, immediate-flip assumptions, DSC input BPC, and adaptive DET sizing.
- Risks: very high cleanup and state-management complexity; shared global `dcn3_1_ip` is used to seed runtime state; teardown again destroys IRQs from inside a pipe loop; there is B0-specific PLL register remapping and temporary register defines in the header, signaling hardware-workaround debt; on non-FPU builds, DP1<->DP2 encoder switching explicitly degrades and asserts.
- Study notes: key routines for understanding behavior, not just object creation, are `dcn31x_populate_dml_pipes_from_context()`, `dcn31_populate_dml_pipes_from_context()`, `dcn31_validate_bandwidth()`, and `dcn31_update_dc_state_for_encoder_switch()`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.h`
- Purpose: public API for DCN31 resource construction plus the extra bandwidth/encoder helpers that DCN31 exposes beyond earlier generations.
- Important symbols/configuration: `TO_DCN31_RES_POOL`, `struct dcn31_resource_pool`, declarations for bandwidth validation/DML helpers, DET-buffer query, encoder-switch update, and `dcn31_create_resource_pool()`. It also exports `dcn3_1_ip`.
- Dependencies/integration: callers can use these entry points to plug DCN31-specific bandwidth and encoder-switch behavior into the broader DC core.
- Risks/study notes: the trailing `#ifndef regPHYPLLF_PIXCLK_RESYNC_CNTL` block is explicitly temporary B0 register plumbing; that kind of compatibility shim is a likely maintenance hotspot.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`
- Purpose: DCN 3.1.4 specialization layered on the DCN31 design. It keeps the same general architecture but swaps in DCN314 register lists, DCCG/HWSEQ/stream-encoder implementations, 4 DSCs, and custom bandwidth hooks.
- Important symbols/configuration: `res_cap_dcn314` largely mirrors DCN31 but raises `num_dsc` to 4; `debug_defaults_drv` adds aggressive clock/power defaults and seamless ODM support; `dcn314_res_pool_funcs` installs `dcn314_validate_bandwidth()`, `dcn314_populate_dml_pipes_from_context()`, `dcn314_update_bw_bounding_box()`, and `get_preferred_eng_id_dpia()`. `dpia_to_preferred_enc_id_table` encodes a preferred DIGC/DIGD mapping for four DPIAs.
- Dependencies: inherits much of DCN31’s constructor stack, but uses `dcn314_*` blocks for init, DCCG, stream encoder, timing generator, HWSEQ, and FPU bandwidth helpers. It also defines its own base-address macros and scratch-register offsets for this ASIC.
- Integration role: `dcn314_resource_construct()` creates the same major objects as DCN31, hard-sets `usb4_dpia_count = 4`, disables some power optimizations at runtime (`disable_dpp_power_gate`, `disable_hubp_power_gate`, `root_clock_optimization = 0`), then exposes DCN314-specific bandwidth and DPIA encoder preferences to the DC core.
- Risks: visible duplication from DCN31 increases divergence risk; teardown retains the IRQ-destroy-in-loop pattern; HPO VPG mapping comments and code are inconsistent (`vpg_inst = hpo_dp_inst + 5` while the comment says it maps to `6-9`), so that mapping merits validation; this snippet uses `dcn3_14_ip` in hubbub/bandwidth paths but does not show local bounding-box initialization.
- Study notes: this file is best read as a delta against `dcn31_resource.c`: focus on the altered register tables, `dcn314_dio_stream_encoder_construct()`, `dcn314_validate_bandwidth()`, and the DPIA preference policy.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.h`
- Purpose: public interface for the DCN314 resource pool.
- Important symbols/configuration: exports `dcn3_14_ip`, `dcn3_14_soc`, `TO_DCN314_RES_POOL`, `struct dcn314_resource_pool`, `dcn314_validate_bandwidth()`, and `dcn314_create_resource_pool()`.
- Dependencies/integration: consumed by the DC core to instantiate the DCN314 backend and to reach the specialized bandwidth validator.
- Risks/study notes: the same pattern of exposing DML globals continues, so bandwidth tuning remains a shared-state concern.
