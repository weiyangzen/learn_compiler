## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_7_0_sm8350.h`
Purpose: static hardware catalog for the SM8350 DPU/MDSS 7.0 block; it binds SoC-specific limits, register windows, interrupt slots, and block inventory into `dpu_sm8350_cfg`.

Important symbols/configuration: `sm8350_dpu_caps` enables source split, dim layer, idle power collapse, and 3D merge; `sm8350_mdp` defines per-SSPP clock-control bits; arrays describe 6 CTLs, 8 SSPPs, 6 layer mixers, 4 DSPPs, 6 pingpongs, 3 merge-3d blocks, 4 DSC instances, 1 WB block, and 4 interfaces; `sm8350_perf_data` sets high/low bandwidth ceilings, prefill lines, QoS/CDP tables, and inefficiency factors.

Dependencies: relies on shared catalog enums/macros/blocks such as `DPU_IRQ_IDX`, `VIG_SDM845_MASK_SDMA`, `dpu_vig_sblk_qseed3_3_0`, `sdm845_lm_sblk`, `sc7280_pp_sblk`, `dsc_sblk_*`, `sdm845_vbif`, and shared QoS tables.

Integration role: consumed by runtime resource-management and register-programming code through the final `const struct dpu_mdss_cfg dpu_sm8350_cfg`; this file is pure data, but it shapes available pipelines, interrupt routing, DP/DSI mapping, DSC topology, and perf voting policy.

Risks: duplicated register/IRQ literals are easy to mis-key; LM4/LM5 lack DSPPs by design and must match higher-level topology assumptions; DSC comment notes paired encoders sharing a base address, so sub-block selection is critical; perf LUTs are marked `FIXME/TODO`, signaling tuning debt.

Study notes: this is a good “full-featured” reference for later generations because it exercises most block types without the extra CWB pingpongs seen in newer parts.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_7_2_sc7280.h`
Purpose: SoC catalog for SC7280 MDSS 7.2, representing a smaller DPU variant than SM8350.

Important symbols/configuration: `sc7280_dpu_caps` lowers blend stages to 7 and max line width to 2400; only 4 CTLs, 1 VIG plus 3 DMA SSPPs, 3 mixers, 1 DSPP, 4 pingpongs, 1 merge-3d block, 1 DSC, 1 WB, and 3 interfaces are present; `sc7280_sspp[0]` uses `dpu_vig_sblk_qseed3_3_0_rot_v2`; `intf_5` is a second DP controller.

Dependencies: reuses many older shared blocks (`DMA_SDM845_MASK_SDMA`, `sdm845_dspp_sblk`, `sdm845_vbif`, `wb2_formats_rgb_yuv`) plus SC7280-specific SSPP/pingpong/mixer definitions.

Integration role: provides the reduced resource topology that `dpu_rm`, CRTC topology selection, and encoder setup must honor; especially important for deciding when dual-LM or DSC paths are even possible.

Risks: asymmetrical LM inventory (`LM_0`, `LM_2`, `LM_3`) and only one DSPP can expose assumptions that mixers/DSPPs are contiguous; `merge_3d = 0` on two pingpongs is a special-case compared with newer catalogs; max line width 2400 is materially tighter than surrounding SoCs.

Study notes: compare this against SM8350 to see what parts of the driver truly depend on catalog counts versus hard-coded expectations.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_0_sc8280xp.h`
Purpose: catalog for SC8280XP MDSS 8.0, modeling a high-end multi-display DPU.

Important symbols/configuration: 6 CTLs, 8 SSPPs, 6 mixers, 4 DSPPs, 6 pingpongs, 3 merge-3d blocks, 6 DSC slices, and 9 interfaces; interfaces expose several DP controllers and explicit MST-paired interfaces; mixer/SSPP lengths grow versus 7.x parts; perf tables switch to `sc8180x_qos_*`.

Dependencies: builds on shared sblocks and formats from older Qualcomm catalogs, but introduces a larger interface matrix and more DSC capacity; still uses `dpu_cdm_5_x` and `sdm845_vbif`.

Integration role: defines a topology capable of multiple DP outputs, MST pairing, and triple DCE groups; encoder code will rely on these counts when mapping physical encoders, DSCs, and pingpongs.

Risks: interface/controller comments matter because multiple INTF IDs share controller IDs for MST; more DSC blocks increase the chance of resource-allocation or flush-mask mismatches; no writeback block is declared here, so clone/CWB use cases differ from related parts.

Study notes: this file is the first in the set where interface inventory becomes a core feature rather than a simple output list.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_1_sm8450.h`
Purpose: SM8450 MDSS 8.1 catalog, structurally close to SC8280XP but oriented around fewer external interfaces and explicit concurrent-writeback support.

Important symbols/configuration: SSPPs use newer `dpu_vig_sblk_qseed3_3_1`; pingpong inventory adds `PINGPONG_CWB_0/1` mapped near the WB block and a fourth merge-3d block `MERGE_3D_3`; includes one WB block and four interfaces; perf data keeps shared QoS tables but sets `min_prefill_lines = 35`.

Dependencies: reuses `sc7280_pp_sblk`, `sdm845_lm_sblk`, `sdm845_dspp_sblk`, shared DSC sblocks, and WB format lists.

Integration role: enables CWB-capable topology in later CRTC/encoder code by exposing extra pingpong/merge-3d resources near writeback; also sets the MDSS version used to select behavior elsewhere.

Risks: CWB pingpongs have no `intr_done`, so users of pingpong arrays must distinguish real-time and CWB entries carefully; shared base-address DSC pairs remain error-prone; perf LUTs are still marked `FIXME/TODO`.

Study notes: this is a useful bridge file between older “display only” catalogs and newer 9.x designs with expanded DMA/CWB arrangements.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_4_sa8775p.h`
Purpose: SA8775P MDSS 8.4 catalog for an automotive-oriented variant similar to SM8450 but with broader DP exposure and altered QoS tables.

Important symbols/configuration: SSPP, LM, DSPP, DSC, WB, and CWB pingpong structure mostly mirrors SM8450; interfaces include DP `INTF_4`, `INTF_6`, `INTF_7`, `INTF_8` with reuse/pairing comments; perf safe LUT becomes `{0xfff0, 0xfff0, 0x1}` and QoS tables switch to `sm6350_qos_linear_macrotile`.

Dependencies: depends on the same shared block descriptors as SM8450 plus `sm6350_qos_linear_macrotile`.

Integration role: data source for runtime resource discovery on SA8775P, especially where controller pairing and perf/QoS behavior differ from otherwise similar 8.1 hardware.

Risks: interface comments suggest nontrivial MST/controller reuse that higher layers must preserve; perf LUT differences may reflect hardware-specific tuning and should not be “normalized” casually; `intf_6`/`intf_7` both comment as paired with `intf_0`, so documentation and code expectations need careful cross-checking elsewhere.

Study notes: this file shows how Qualcomm evolves catalogs largely by reusing block topology but swapping perf and output-controller wiring.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_0_sm8550.h`
Purpose: SM8550 MDSS 9.0 catalog; it marks a generational step where much of the per-SSPP clock-control table disappears from the catalog.

Important symbols/configuration: `sm8550_mdp.clk_ctrls` only defines `DPU_CLK_CTRL_REG_DMA`; SSPPs grow to 10 entries with new DMA4/DMA5 cursor-capable pipes and use `dpu_vig_sblk_qseed3_3_2`; CWB pingpongs move to base `0x66000/0x66400`; VBIF switches to `sm8550_vbif`.

Dependencies: shares many older blocks but introduces newer VIG sub-block data and a new VBIF definition.

Integration role: advertises expanded DMA inventory to plane/resource code and newer VBIF/perf policy to bus/clock programming; absence of SSPP/DMA `clk_ctrl` fields changes how clock gating is described for this SoC family.

Risks: code that assumes SSPP `clk_ctrl` is always populated may break on 9.x; larger DMA count increases zpos/resource-allocation corner cases; CWB and merge-3d offsets changed again, so register assumptions cannot be copied from 8.x.

Study notes: compare this file against SM8450 to isolate what genuinely changed in 9.x: fewer explicit clock gates in catalog, more DMA pipes, newer VBIF.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_1_sar2130p.h`
Purpose: SAR2130P MDSS 9.1 catalog, closely derived from SM8550 with one notable perf-policy difference.

Important symbols/configuration: hardware inventory is effectively the SM8550 shape; `sar2130p_perf_data.cdp_cfg` disables both read/write CDP entries (`0,0`), unlike the enabled CDP settings in neighboring files; VBIF remains `sm8550_vbif`.

Dependencies: same shared sblocks/QoS tables as SM8550, plus shared 9.x resource layout.

Integration role: exposes a hardware layout compatible with SM8550-style runtime code but changes bus/cache policy through the perf config.

Risks: the disabled CDP configuration is easy to miss because most other fields are copied from SM8550; blindly sharing perf assumptions across 9.x parts would be wrong here.

Study notes: this file is a good example of why the perf tables matter independently of the visible block counts.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_2_x1e80100.h`
Purpose: X1E80100 MDSS 9.2 catalog, another 9.x high-end topology with the broad SC8280XP-style interface matrix.

Important symbols/configuration: SSPPs use `dpu_vig_sblk_qseed3_3_3`; inventory matches the larger 9-interface pattern with DP controllers 0/1/2/3 and MST-paired interfaces; CWB pingpongs and merge-3d layout match other 9.x parts; VBIF is `sm8550_vbif`.

Dependencies: shared 9.x framework plus the newest visible VIG sub-block descriptor `qseed3_3_3`.

Integration role: feeds the same encoder/CRTC resource model as SC8280XP-like parts, but on 9.2 hardware with updated VIG capabilities.

Risks: high similarity to SC8280XP and SM8550 makes accidental copy/paste edits plausible; wide interface inventory plus updated SSPP block definition can hide subtle incompatibilities.

Study notes: use this alongside SC8280XP and SM8550 to separate “interface topology family” from “MDSS major/minor generation.”

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_irq.h`
Purpose: public header for core DPU IRQ lifecycle, dispatch, callback registration, and debugfs exposure.

Important symbols/configuration: declares install/uninstall hooks, top-level handler `dpu_core_irq`, register read helper `dpu_core_irq_read`, per-IRQ callback register/unregister functions, and `dpu_debugfs_core_irq_init`.

Dependencies: pulls in `dpu_kms.h` and `dpu_hw_interrupts.h`; types rely on `struct msm_kms`, `struct dpu_kms`, `irqreturn_t`, and `struct dentry`.

Integration role: provides the interrupt abstraction layer used by encoders and other blocks to wait on named interrupt indices rather than wiring registers directly.

Risks: API suggests dynamic callback registration by IRQ index, so lifetime and unregister ordering are important; header alone does not reveal locking or callback context guarantees.

Study notes: keep this in mind while reading encoder wait paths, which use `dpu_core_irq_read` and IRQ indices from the catalog headers.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.c`
Purpose: implements bandwidth/clock estimation, validation, runtime voting, and debugfs controls for DPU core performance.

Important symbols/configuration: `enum dpu_perf_mode` introduces normal/minimum/fixed tuning modes; `_dpu_core_perf_calc_bw` sums `plane_fetch_bw`, `_dpu_core_perf_calc_clk` derives a mode clock or per-plane max, `dpu_core_perf_crtc_check` enforces `max_bw_high`, `dpu_core_perf_crtc_update` updates ICC bandwidth and OPP clock votes, `dpu_core_perf_crtc_release_bw` drops votes after frame completion.

Dependencies: uses DRM atomic iteration, DPU CRTC/plane state helpers, interconnect API `icc_set_bw`, power OPP API `dev_pm_opp_set_rate`, debugfs, tracing, and perf config from the catalog.

Integration role: sits between atomic state computation and hardware/runtime PM. `dpu_crtc_atomic_check` populates `new_perf`, `atomic_flush` calls update-before-kickoff, and commit completion / frame-done release paths lower votes later.

Risks: `dpu_crtc_get_client_type()` currently returns `RT_CLIENT` whenever `crtc->state` exists, so NRT behavior is effectively unreachable from visible code; `dpu_core_perf_crtc_check` only uses `max_bw_high`, ignoring low-bandwidth thresholds here; `_dpu_core_perf_crtc_update_bus` ignores `icc_set_bw` return values; “minimum” mode actually drives max core clock in `_dpu_core_perf_get_core_clk_rate`, so naming is counterintuitive.

Study notes: the core idea is two-phase voting: raise bandwidth/clock pre-kickoff when needed, lower them on commit completion or explicit release. Debugfs can force modes and fixed votes for bring-up/testing.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.h`
Purpose: type and API declarations for the core performance subsystem.

Important symbols/configuration: `struct dpu_core_perf_params` carries `max_per_pipe_ib`, `bw_ctl`, and `core_clk_rate`; `struct dpu_core_perf` stores platform perf config, current/max clocks, tuning mode, bandwidth-release control, and fixed vote overrides; exported functions cover adjusted clock calculation, CRTC check/update/release, init, and debugfs init.

Dependencies: depends on Linux types, DRM CRTC headers, and `dpu_hw_catalog.h` for `struct dpu_perf_cfg`.

Integration role: shared contract between catalog data, `dpu_kms` state holders, and runtime CRTC code.

Risks: header exposes mutable debug controls directly in the perf struct; no explicit locking contract is documented here, so callers need to respect usage patterns from the `.c` file.

Study notes: most higher-level code only cares about `new_perf` versus `cur_perf` and the exported update/check functions.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.c`
Purpose: main virtual CRTC implementation for the DPU driver, covering atomic check/begin/flush/enable/disable, mixer/blend programming, color management, CRC capture, frame-event handling, resource assignment, and debugfs.

Important symbols/configuration: `_dpu_crtc_blend_setup*` builds stage/mixer programming from plane state; `_dpu_crtc_check_and_setup_lm_bounds` splits output across mixers with max-width enforcement; `_dpu_crtc_setup_cp_blocks` programs PCC/gamma through DSPP ops; `dpu_crtc_atomic_check` allocates RM resources, assigns planes, updates dirtyfb requirements, and invokes perf checks; `dpu_crtc_commit_kickoff` coordinates encoder kickoffs and frame-pending accounting; CRC support spans `dpu_crtc_parse_crc_source`, MISR setup, and vblank-time collection; frame events are processed asynchronously through `kthread_work`.

Dependencies: heavy coupling to DRM atomic helpers, DPU RM/global state, encoder APIs, plane state, VBIF error clearing, perf subsystem, DSPP/LM/CTL hardware ops, and runtime PM.

Integration role: central orchestration point between user-visible DRM state and low-level DPU hardware programming. It bridges plane composition, resource reservation, perf voting, encoder scheduling, vblank/CRC reporting, and teardown.

Risks: `dpu_crtc_get_client_type()` from the header makes all valid CRTCs look RT, which affects perf aggregation and NRT handling; `atomic_inc(&bandwidth_ref)` in `atomic_check` has no visible rollback on failure in this file; `_dpu_crtc_check_and_setup_lm_bounds` naïvely splits width equally and may not handle odd-pixel or more complex ROI cases beyond what unseen code tolerates; `_dpu_crtc_setup_cp_blocks` allocates gamma LUT memory during atomic begin; frame event pool is only 4 entries, so heavy event bursts can overflow and ratelimit-log.

Study notes: read this with the catalog files open. Many behaviors are data-driven: mixer counts, DSPP presence, 3D merge, and CWB capability all come from the selected `dpu_mdss_cfg`.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.h`
Purpose: declarations for DPU CRTC objects, state containers, frame events, CRC source enums, and public helper APIs.

Important symbols/configuration: `enum dpu_crtc_client_type`, SMMU transition enums, `enum dpu_crtc_crc_source`; `struct dpu_crtc` holds runtime event state, frame-pending tracking, perf state, and SMMU status; `struct dpu_crtc_state` extends atomic state with bandwidth flags, LM bounds, perf request, mixer assignments, and CRC bookkeeping.

Dependencies: includes `dpu_kms.h` and `dpu_core_perf.h`, plus DRM/kthread types.

Integration role: shared state contract used by `dpu_crtc.c`, perf code, encoder callbacks, and resource-management code.

Risks: `dpu_crtc_get_client_type()` currently returns `RT_CLIENT` for any CRTC with a state pointer and only `NRT_CLIENT` for null-state cases, which is likely too coarse for the documented RT/NRT distinction; `DPU_CRTC_FRAME_EVENT_SIZE` is 4 while a separate `DPU_CRTC_MAX_EVENT_COUNT` macro says 16 and is unused here, suggesting stale or mismatched assumptions.

Study notes: this header reveals the intended model: CRTC owns virtual composition/runtime state, while hardware-resource specifics live in mixer arrays filled during atomic check.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.c`
Purpose: virtual encoder implementation that aggregates one or more physical encoders, manages runtime resource control, DSC/CWB/CDM helpers, IRQ-driven frame completion, mode-set resource binding, vblank/CRC hooks, and commit/kickoff sequencing.

Important symbols/configuration: `struct dpu_encoder_virt` is the core runtime object; `enum dpu_enc_rc_events/states` implements a small resource-control state machine for clocks/IRQs/idle collapse; `dpu_encoder_update_topology` contributes LM/INTF/DSC/CDM needs to CRTC resource selection; `dpu_encoder_prepare_for_kickoff`, `dpu_encoder_kickoff`, and `dpu_encoder_frame_done_callback` form the commit execution path; helper code configures split pipes, dither, DSC, CWB, CDM, and interrupt waits.

Dependencies: uses DRM encoder helpers, DPU RM/global state, physical encoder backends, core IRQ API, DP/DSI/WB helpers from the wider MSM driver, runtime PM, timers/workqueues, and snapshot/tracing support.

Integration role: bridge between CRTC state and hardware-facing physical encoders. It binds reserved pingpongs/CTLs/DSCs/CWBs to physical encoders during mode set, participates in topology negotiation during atomic check, and returns frame/vblank events back to the CRTC.

Risks: resource-control correctness depends on subtle state transitions and concurrent timer/work/IRQ interactions; `frame_busy_mask[0]` is used as a scalar “any busy” test on a bitmap, which works only because the bitmap is stored as words and bit 0’s word is checked directly; several paths assume `cur_master` exists once enabled; clone/CWB paths short-circuit flush/start behavior and are easy to regress; timeout handling can snapshot once and then continue, so repeated latent failures may be partially masked.

Study notes: mentally separate three layers here: virtual encoder policy, physical encoder ops, and data-driven resource binding from the catalog/RM. The file is big, but most functions fit one of those roles.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder.h`
Purpose: public declarations for encoder-facing events, display-info input, and the virtual encoder API used by CRTC and other DPU subsystems.

Important symbols/configuration: frame event bits (`DONE`, `ERROR`, `PANEL_DEAD`, `IDLE`), `IDLE_TIMEOUT`, `MAX_H_TILES_PER_DISPLAY`, `struct msm_display_info`, and exported functions for CRTC assignment, vblank toggling, kickoff lifecycle, timing queries, waits, topology updates, CRC support, writeback job prep/cleanup, and commit validation.

Dependencies: depends on DRM CRTC types and `dpu_hw_mdss.h` enums.

Integration role: narrow interface between encoder internals and the rest of the DPU driver; CRTC code mainly uses these functions without needing `struct dpu_encoder_virt`.

Risks: header exposes timing/clone/topology features without documenting callback context or locking expectations; `IDLE_TIMEOUT` is a macro expression whose exact value is easy to overlook.

Study notes: when reading callers, map them back to the bigger subsystems in `dpu_encoder.c`: topology negotiation, kickoff, synchronization, and event routing.
