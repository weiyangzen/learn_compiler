## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.c`
Purpose: common Adreno DRM/MSM runtime implementation for firmware loading, VM/MMU setup, fault handling, ringbuffer control, GPU state capture, power level discovery, and core init/cleanup.

Important symbols/configuration:
- Module param `address_space_size` overrides private GPU VA size globally.
- `zap_available` caches whether secure “zap shader” loading is supported.
- Firmware path selection is centralized in `adreno_request_fw()` with `FW_LOCATION_*` state, preferring `qcom/` direct loads, then legacy paths, then helper-backed loads.
- `adreno_private_vm_size()` derives VA from TTBR1 IAS unless overridden or forced by `ADRENO_QUIRK_4GB_VA`.
- Fault flow is split between `adreno_fault_handler()`, `adreno_check_and_reenable_stall()`, and crashstate capture helpers.
- Debug/coredump helpers serialize ring/register state and optionally ASCII85-encode payloads.

Dependencies/integration:
- Ties together Qualcomm SCM/PAS auth, MDT firmware loader, OCMEM, OPP, nvmem speedbin, IOMMU/MMU plumbing, GEM VM creation, runtime PM, and MSM DRM-private fault controls.
- Exposes the common entrypoints consumed by generation-specific code through `struct adreno_gpu_funcs` and `msm_gpu_init()`.

Risks:
- `zap_available` is process-global, so one probe-time failure can suppress zap loading for later devices in the same kernel.
- `adreno_fw_create_bo()` strips the first 4 firmware bytes by convention; callers must know that format.
- `adreno_fault_handler()` intentionally disables stall-on-fault for 500 ms after a fault storm, which can reduce diagnostic fidelity for subsequent faults.
- `adreno_request_fw()` mutates `fwloc` based on first success/failure; mixed firmware layouts across boots or devices are a subtle test axis.

Study notes:
- Read this together with `adreno_gpu.h`, `msm_gpu.*`, and generation-specific GPU files to see how the common layer hands off timestamping, MMU fault decoding, and power sequencing.
- The secure firmware path (`adreno_zap_shader_load()` / `zap_shader_load_mdt()`) is a key boot dependency for newer secure-mode parts.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gpu.h`
Purpose: common Adreno type/macro header defining GPU families, quirks, firmware slots, identification helpers, ring packet emitters, VM constants, and the `struct adreno_gpu` contract used by all generation-specific drivers.

Important symbols/configuration:
- `enum adreno_family` encodes generation/sub-generation grouping used throughout feature gating.
- `struct adreno_info` is the per-SKU descriptor: chip IDs, family, firmware names, GMEM size, quirks, zap firmware, inactivity period, speedbins, and optional a6xx metadata.
- `struct adreno_gpu_funcs` is the per-generation vtable layered on top of `msm_gpu_funcs`.
- Packet helpers `OUT_PKT0/2/3/4/7`, `PKT4`, `PKT7`, and `PM4_PARITY()` define ring encoding rules.
- Many `adreno_is_*()` inline helpers are hardcoded against `revn` or `chip_ids[0]`.
- `ADRENO_VM_START` intentionally pushes GPU VAs above 32-bit space.

Dependencies/integration:
- Includes PM4/register XML headers, UBWC config types, and MSM GPU core definitions.
- Serves as the ABI between common code in `adreno_gpu.c` and generation-specific source files.

Risks:
- `ADRENO_PROTECT_RDONLY` appears malformed: it lacks the `|` after `(1 << 29)`, so the macro text is syntactically suspicious and should be treated as a likely bug in this snapshot.
- Some identification helpers key only off `chip_ids[0]`, which assumes the first table entry is canonical.
- Header exposes many SoC-specific hardcoded IDs; maintenance risk is high when new derivatives arrive.

Study notes:
- `struct adreno_gpu` fields worth tracking are `info`, `funcs`, `fwloc`, `fw[]`, `ubwc_config`, `gmu_is_wrapper`, and `fault_coredump_done`.
- The packet emitters and `get_wptr()` are the minimum needed to follow command stream construction in later files.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_10_0_sm8650.h`
Purpose: static DPU catalog for SM8650/MDSS 10.0, describing display blocks, register ranges, IRQ wiring, performance limits, and feature capabilities.

Important symbols/configuration:
- `sm8650_dpu_caps` enables src split, dim layer, idle PC, and 3D merge; mixer blend stages = `0xb`.
- Block inventories: 6 CTLs, 10 SSPPs, 6 mixers, 4 DSPPs, 10 pingpongs (including 4 CWB pingpongs), 5 merge-3d blocks, 6 DSC endpoints, 1 WB, 4 CWB blocks, 4 interfaces.
- Uses `dpu_vig_sblk_qseed3_3_3`, `sdm845_lm_sblk`, `sdm845_dspp_sblk`, `sc7280_pp_sblk`, `dsc_sblk_*`.
- `dpu_sm8650_cfg` assembles the final `dpu_mdss_cfg` and points at `sm8650_vbif`.

Dependencies/integration:
- Pure data header consumed by the DPU catalog selection logic at probe time.
- Reuses many shared sub-block descriptors and QoS tables from older platforms.

Risks:
- Heavy reuse of older `sdm845`/`sc7280` sub-block definitions means correctness depends on those shared descriptors matching this SoC’s actual register semantics.
- CWB and pingpong pairing is dense; mistakes here tend to surface as writeback/CWB routing failures rather than compile errors.

Study notes:
- Good baseline for comparing later MDSS 12.x/13.x parts: same overall topology style, incremental block count/size changes.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_0_sm8750.h`
Purpose: DPU catalog for SM8750/MDSS 12.0, expanding the SM8650-style topology with more mixers/pingpongs/DSCs and updated sub-block descriptors.

Important symbols/configuration:
- VIG blocks move to `dpu_vig_sblk_qseed3_3_4`.
- 8 mixers, 8 pingpongs, 6 merge-3d blocks, 8 DSC endpoints, 4 DSPPs, 4 interfaces.
- `sm8750_lm_sblk`, `sm8750_dspp_sblk`, `sm8750_dsc_sblk_*` indicate new local per-block layouts.
- Perf limits rise to `max_bw_high = 28500000`.

Dependencies/integration:
- Still uses `dpu_cdm_5_x`, `sc7280_pp_sblk`, and shared `sc7180_*` QoS tables.
- Final config object is `dpu_sm8750_cfg`.

Risks:
- `dpu_sm8750_cfg` sets `.cwb = sm8650_cwb` instead of `sm8750_cwb`; that is a visible copy/paste bug and likely mis-describes CWB register sizes (`0x20` locally vs `0x8` in SM8650).
- `.vbif = &sm8650_vbif` may be intentional reuse, but it is another cross-SoC dependency to verify.
- Interface register lengths increase to `0x4bc`; consumers must match the newer layout.

Study notes:
- Compare directly with `dpu_10_0_sm8650.h` to see the 12.0 expansion: extra LM/PP/DSC resources and larger merge/cwb blocks.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_2_glymur.h`
Purpose: DPU catalog for Glymur/MDSS 12.2, a larger multi-output design derived from SM8750 with more CTLs, DSPPs, interfaces, and a reduced CWB pingpong set.

Important symbols/configuration:
- 8 CTLs, 8 mixers, 8 DSPPs, 8 DSI/DP interfaces, 4 merge-3d blocks, 8 DSC endpoints.
- `glymur_intf[]` exposes multiple DP controllers and explicit MST pairings (`intf_0/3`, `intf_4/8`, `intf_6/7`).
- Uses `sm8750_*` sblks for mixers/DSPPs/DSCs.

Dependencies/integration:
- Built as another static `dpu_mdss_cfg`, reusing `dpu_cdm_5_x`, `sc7280_pp_sblk`, and older QoS tables.
- Shares a lot of structure with `sm8750`, but not all block counts match.

Risks:
- `dpu_glymur_cfg` also sets `.cwb = sm8650_cwb` instead of the local `glymur_cwb`; visible mismatch.
- Only two CWB pingpong blocks are declared, while four `glymur_cwb[]` entries exist; study intended CWB topology carefully before assuming 1:1 mapping.
- Many DP interfaces/controllers increase routing complexity; failures will likely be topology-specific.

Study notes:
- This file is useful for understanding how the catalog scales to high-port-count systems without changing the overall schema.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_4_eliza.h`
Purpose: reduced MDSS 12.4 catalog for Eliza, with smaller block counts and much lower bandwidth ceilings than the flagship 12.x parts.

Important symbols/configuration:
- 4 CTLs, 2 VIG + 4 DMA SSPPs, 4 mixers, 3 DSPPs, 4 primary pingpongs plus 4 CWB pingpongs, 4 merge-3d blocks, 3 DSC endpoints, 4 interfaces.
- Perf profile is notably lower: `max_bw_low = 6800000`, `max_bw_high = 14200000`, `min_dram_ib = 1600000`.
- Keeps `sm8750_*` block descriptors for LM/DSPP/DSC.

Dependencies/integration:
- Final `dpu_eliza_cfg` plugs into the common catalog framework and reuses `sm8650_vbif`.

Risks:
- DSPP count is 3 while mixer count is 4; `lm_3` has no `dspp`, so any code assuming full LM→DSPP coverage would be wrong.
- The final `eliza_intf[]` entry lacks a trailing comma; valid C, but easy to misread during edits.

Study notes:
- Good example of the same generation schema being scaled down aggressively for a lower-tier part.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_13_0_kaanapali.h`
Purpose: MDSS 13.0 catalog for Kaanapali, with a new address map, new pingpong/CDM generation, and enlarged resource ranges.

Important symbols/configuration:
- All major block bases move far upward (e.g. mixers around `0x103000`, interfaces around `0x18d000`).
- SSPP lengths shrink to `0x84`, implying newer register packing around `dpu_vig_sblk_qseed3_3_5`.
- Uses `kaanapali_pp_sblk` and `dpu_cdm_13_x`, distinguishing it from earlier 5.x CDM-based platforms.
- Perf QoS tables switch to `kaanapali_qos_*`.

Dependencies/integration:
- Still reuses `sm8750_lm_sblk`, `sm8750_dspp_sblk`, `sm8750_dsc_sblk_*`, and `sm8650_vbif`.
- `dpu_kaanapali_cfg` is the top-level selector object.

Risks:
- `.cwb = sm8650_cwb` is again a visible mismatch against local `kaanapali_cwb`; likely another catalog assembly bug.
- New base map plus reused older sblks is a combination worth validating carefully in bring-up.
- License tag differs (`GPL-2.0-only OR BSD-2-Clause`), which matters for provenance tracking.

Study notes:
- This file marks a real generational shift: new CDM generation, new pp sblk, and substantially different physical register layout.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_1_14_msm8937.h`
Purpose: early/low-end MDSS 1.14 catalog for MSM8937 with compact block counts and legacy clock-control layout.

Important symbols/configuration:
- Single `dpu_mdp_cfg` array entry instead of scalar `mdp`.
- 1 VIG, 2 RGB, 1 DMA/CURSOR SSPPs; 2 mixers; 2 pingpongs; 1 DSPP; 2 DSI interfaces.
- Uses `DPU_CLK_CTRL_*` gates per block and older `*_qseed2`/`msm8996_pp_sblk` descriptors.
- Perf numbers are small and include detailed prefill tuning knobs beyond newer headers.

Dependencies/integration:
- Uses `dpu_cdm_1_x_4_x` and `msm8996_vbif`.
- Catalog shape reflects older hardware with explicit RGB SSPPs and fewer composite blocks.

Risks:
- Low bandwidth margins (`3.1 GB/s`) and small pixel RAM make this platform sensitive to perf-table mistakes.
- Because `mdp` is an array here but a pointer to scalar in many newer files, code readers should not overgeneralize catalog structure.

Study notes:
- Useful reference for older DPU schema before merge-3d, wb, cwb, and more advanced pingpong topology were added.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_1_15_msm8917.h`
Purpose: MDSS 1.15 catalog for MSM8917, a further cut-down variant of the MSM8937-era design.

Important symbols/configuration:
- Only 1 mixer, 1 pingpong, 1 DSPP, 1 DSI interface.
- Pixel RAM is reduced to `16 * 1024`; perf limits are lower than MSM8937.
- Reuses `VIG_MSM8953_MASK`, `dpu_vig_sblk_qseed2`, `msm8998_lm_sblk`, `msm8996_pp_sblk`.

Dependencies/integration:
- Same overall old-generation schema as MSM8937/MSM8953 with `dpu_cdm_1_x_4_x` and `msm8996_vbif`.

Risks:
- Header guard names are mismatched: file is `1_15_msm8917`, but guard is `_DPU_1_14_MSM8917_H`; that is a visible maintenance bug and can cause confusion/collision.
- Single-pipeline topology leaves little room for fallback routing if another catalog field is wrong.

Study notes:
- Compare with MSM8937 to see what was removed: one LM/PP/INTF path instead of dual paths, much smaller RAM/bandwidth.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_1_16_msm8953.h`
Purpose: MDSS 1.16 catalog for MSM8953, structurally close to MSM8937 but with its own perf envelope.

Important symbols/configuration:
- Same major topology as MSM8937: 1 VIG, 2 RGB, 1 DMA, 2 mixers, 2 pingpongs, 1 DSPP, 2 DSI interfaces.
- `max_bw_* = 3400000`, slightly higher than MSM8937.
- Shared older sub-block descriptors dominate (`qseed2`, `msm8996_pp_sblk`, `msm8998_lm_sblk`).

Dependencies/integration:
- Uses `msm8996_vbif` and `dpu_cdm_1_x_4_x`; intended as another data-only platform descriptor.

Risks:
- The close similarity to MSM8937/MSM8917 makes copy/paste regressions plausible; differences are mostly numeric.
- RGB SSPPs still matter here, unlike later DMA/VIG-only designs.

Study notes:
- Treat this family of 1.x headers as the old-DPU reference set for low-end Qualcomm display hardware.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_1_7_msm8996.h`
Purpose: richer MDSS 1.7 catalog for MSM8996 with 4 VIGs, 4 RGBs, dual DMA, DSC blocks, dual DSPPs, and HDMI support.

Important symbols/configuration:
- Mixers are asymmetrical: LM_0/1 and LM_2/5 are the defined pairs.
- `intf_0` is `INTF_NONE`, while `intf_1/2` are DSI and `intf_3` is HDMI.
- Includes two DSC blocks at `0x80000`/`0x80400`.
- Perf data still uses the older detailed prefill model.

Dependencies/integration:
- Uses legacy `dpu_cdm_1_x_4_x`, `msm8996_vbif`, `msm8996_pp_sblk`, and `qseed2` VIG descriptors.
- Bridges early high-end display hardware into the common DPU framework.

Risks:
- Non-contiguous LM numbering (`2` paired with `5`) is easy to mishandle in code reviews.
- `INTF_NONE` on interface 0 means interface index is not equivalent to usable output.

Study notes:
- This is the clearest old-generation example of mixed DSI/HDMI routing and early DSC support.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_0_msm8998.h`
Purpose: MDSS 3.0 catalog for MSM8998, representing the transition toward modern DPU features: dim layer, idle PC, 3D merge capability flag, more DMA/cursor resources, and refined VIG blocks.

Important symbols/configuration:
- 4 VIG + 4 DMA-family SSPPs, 4 mixers (LM_0/1 and LM_2/5), 4 pingpongs, 2 DSCs, 2 DSPPs, DP/DSI/HDMI interfaces.
- `msm8998_mdp` is scalar, unlike older array-based MDP configs.
- Uses `dpu_vig_sblk_qseed3_1_2`, newer than qseed2.
- `ctl_0` and `ctl_2` carry `DPU_CTL_SPLIT_DISPLAY`.

Dependencies/integration:
- Uses `msm8998_vbif`, `dpu_cdm_1_x_4_x`, and multiple shared msm8998 QoS tables.

Risks:
- Capability flag says `has_3d_merge = true`, but no explicit merge-3d block array exists in this header; support is not modeled the same way as newer generations.
- Cursor capability is attached to DMA2/3 via feature masks rather than separate units.

Study notes:
- Good midpoint between old 1.x catalogs and newer 4.x+ schemas.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_2_sdm660.h`
Purpose: MDSS 3.2 catalog for SDM660, a trimmed msm8998-like design with fewer VIGs and no HDMI interface in the visible catalog.

Important symbols/configuration:
- 2 VIGs, 3 DMA-family SSPPs, 4 mixers (LM_0/1 and LM_2/5), 4 pingpongs, 2 DSCs, 2 DSPPs, DP + dual DSI interfaces.
- Reuses msm8998 sub-blocks and QoS tables nearly wholesale.
- Perf `min_core_ib` is higher than msm8998 (`3100000`).

Dependencies/integration:
- Top-level config `dpu_sdm660_cfg` points at `msm8998_vbif` and `dpu_cdm_1_x_4_x`.

Risks:
- Since this is largely a reduction of MSM8998, validation should focus on removed resources and whether software assumptions still match reduced block counts.

Study notes:
- Compare against `dpu_3_0_msm8998.h`; this file mostly deletes hardware rather than redefining the schema.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_3_sdm630.h`
Purpose: MDSS 3.3 catalog for SDM630, a lower-end derivative of the msm8998/sdm660-era design.

Important symbols/configuration:
- 1 VIG, 3 DMA-family SSPPs, 2 mixers, 2 pingpongs, 1 DSPP, DP + single DSI interface.
- Uses the same qseed3_1_2 VIG block and msm8998/SDM845-era sub-block descriptors.
- Perf bandwidth is cut to `4100000`.

Dependencies/integration:
- Shares `msm8998_vbif`, `dpu_cdm_1_x_4_x`, and msm8998 QoS tables with nearby 3.x parts.

Risks:
- Like MSM8917, this reduced topology gives little redundancy; pairings are implicit and sparse.
- `has_3d_merge = true` in caps again appears without explicit merge-3d block modeling in this older schema.

Study notes:
- Another example where caps can overstate feature resemblance relative to the much smaller instantiated block set.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_0_sdm845.h`
Purpose: MDSS 4.0 catalog for SDM845, a major modern baseline with full 4-VIG/4-DMA composition, 4 DSPPs, 4 DSCs, split-display CTLs, and DP MST-style paired interfaces.

Important symbols/configuration:
- `sdm845_dpu_caps` includes all major modern flags plus 11 blend stages.
- Control block sizes grow to `0xe4` and carry interrupt start indices.
- Sub-blocks move to `qseed3_1_3`, `sdm845_lm_sblk`, `sdm845_dspp_sblk`, `sdm845_pp_sblk`.
- `dpu_sdm845_cfg` uses `sdm845_vbif`.

Dependencies/integration:
- This header is reused heavily by later derivative catalogs for sub-block definitions, perf tables, interfaces, and pingpongs.

Risks:
- Because many later SoCs inherit pieces from here, any misunderstanding of SDM845 shared blocks propagates widely.
- Split-display support is per-CTL and not universal.

Study notes:
- This is the key template for many 4.x–6.x Snapdragon display variants.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_1_sdm670.h`
Purpose: MDSS 4.1 catalog for SDM670, mostly a partial override layer on top of SDM845 definitions.

Important symbols/configuration:
- Defines only SoC-specific `mdp`, `sspp`, `lm`, `dspp`, `dsc`, and version; it reuses `sdm845_ctl`, `sdm845_pp`, `sdm845_intf`, and `sdm845_perf_data`.
- SSPP set is reduced to 2 VIGs and 3 DMA-family blocks.

Dependencies/integration:
- Strong dependency on `dpu_4_0_sdm845.h` symbols being visible in the same translation unit or include chain.
- Final config is effectively “SDM845 with a smaller resource table.”

Risks:
- `sspp_1` uses `.clk_ctrl = DPU_CLK_CTRL_VIG0` instead of `VIG1`; that looks like a visible copy/paste bug.
- This header is incomplete on its own by design; include-order assumptions matter.

Study notes:
- Treat this as an overlay catalog, not a standalone specification.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_5_0_sm8150.h`
Purpose: MDSS 5.0 catalog for SM8150 with 6 mixers/pingpongs, merge-3d blocks, writeback, and updated qseed3_1_4 VIG blocks.

Important symbols/configuration:
- 6 CTLs, 4 VIG + 4 DMA SSPPs, 6 mixers, 4 DSPPs, 6 pingpongs, 3 merge-3d blocks, 4 DSCs, 1 WB, 4 interfaces.
- Adds `DPU_CLK_CTRL_WB2` and explicit `merge_3d` mapping on pingpong blocks.
- Uses `sm8150_qos_linear` but still reuses `sc7180_*` macrotile/NRT tables.

Dependencies/integration:
- Final `dpu_sm8150_cfg` uses `dpu_cdm_5_x` and `sdm845_vbif`.
- This is a major branch point for later 5.x derivatives.

Risks:
- Multiple resource types now interact: LM↔PP↔merge3d↔WB/INTF mapping mistakes become easier.
- Max linewidth is capped at `4096`, unlike some earlier `DEFAULT_DPU_OUTPUT_LINE_WIDTH` designs.

Study notes:
- Compare with SDM845 to see the shift from 4-pingpong to 6-pingpong plus explicit merge-3d/writeback modeling.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_5_1_sc8180x.h`
Purpose: MDSS 5.1 catalog for SC8180X, structurally similar to SM8150 but larger in DSC and interface count for multi-display systems.

Important symbols/configuration:
- 6 DSC blocks, 6 interfaces, 6 mixers/pingpongs, 1 WB.
- `intf_3` is a DP MST helper with dummy `controller_id = 999`, explicitly marked unsupported.
- Reuses most SM8150-style blocks and perf modeling.

Dependencies/integration:
- Uses `dpu_cdm_5_x`, `sdm845_vbif`, shared qseed3_1_4 VIGs, and SDM845 sub-blocks.

Risks:
- Dummy controller ID `999` is a strong sign that consumers must special-case this interface rather than treating all IDs uniformly.
- Another topology with many outputs and MST plumbing, so routing bugs are likely configuration-specific.

Study notes:
- This file shows how the catalog models “present in hardware but not fully supported” resources.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_5_2_sm7150.h`
Purpose: MDSS 5.2 catalog for SM7150, a midrange derivative with no SDMA, fewer mixers, smaller max linewidth, and reduced merge-3d/DSC counts.

Important symbols/configuration:
- Uses `*_MASK_NO_SDMA` feature masks and `dpu_vig_sblk_qseed3_2_4`.
- 2 VIGs, 3 DMA-family SSPPs, 4 mixers, 2 DSPPs, 4 pingpongs, 2 merge-3d blocks, 2 DSCs, 1 WB.
- `max_linewidth = 2880`.

Dependencies/integration:
- Reuses SDM845 LMs/DSPPs/PPs, CDM 5.x, and many shared QoS tables.

Risks:
- Loss of SDMA capability is encoded in feature masks only; callers need to respect that instead of assuming SM8150 equivalence.
- Resource IDs are slightly irregular (`sspp_2` is `SSPP_DMA0`), so name/index assumptions are unsafe.

Study notes:
- Good example of how feature masks, not just block count, differentiate close-generation parts.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_5_3_sm6150.h`
Purpose: MDSS 5.3 catalog for SM6150, a smaller 5.x design with no merge-3d/DSC modeled and a limited LM/PP topology.

Important symbols/configuration:
- 1 VIG + 4 DMA-family SSPPs, 3 mixers, 1 DSPP, 3 pingpongs, 1 WB, DP + DSI + paired DP-MST interface.
- `max_mixer_blendstages = 0x9`, `max_linewidth = 2160`.
- Uses `qseed3_2_4` VIG blocks with SDMA enabled.

Dependencies/integration:
- `dpu_sm6150_cfg` still uses `dpu_cdm_5_x` and `sdm845_vbif`, but the modeled hardware set is much smaller than SM8150.

Risks:
- No explicit merge-3d or DSC blocks means software paths must tolerate their absence even within the 5.x family.
- Only LM_0 has DSPP; LM_1/2 do not, which matters for color processing assumptions.

Study notes:
- Useful contrast with SM7150: same major version family, very different capabilities.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_5_4_sm6125.h`
Purpose: MDSS 5.4 catalog for SM6125, a low-end 5.x configuration with 1 VIG, 2 DMA blocks, 2 mixers, 1 DSPP, and no merge-3d/DSC entries.

Important symbols/configuration:
- `max_mixer_blendstages = 0x6`, `max_linewidth = 2160`.
- `intf_1.controller_id = 0` rather than `MSM_DSI_CONTROLLER_0`; visible style inconsistency but may be intentional if enums map that way.
- LM pair is explicit (`LM_0` ↔ `LM_1`) even though only one DSPP exists.

Dependencies/integration:
- Reuses SDM845 LM/DSPP/PP blocks and shared QoS tables while remaining in `dpu_cdm_5_x`.

Risks:
- Controller ID literal `0` should be verified against the enum definition.
- `pingpong.merge_3d = 0` is a sentinel-style encoding; code must not treat it as a real merge block.

Study notes:
- This is another case where 5.x major version does not imply high-end feature presence.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_0_sm8250.h`
Purpose: MDSS 6.0 catalog for SM8250, a modern full-featured design with reg-DMA, WB, merge-3d, DSC, and six-pipeline composition.

Important symbols/configuration:
- Adds `DPU_CLK_CTRL_REG_DMA`.
- Uses `dpu_vig_sblk_qseed3_3_0`.
- 6 mixers/pingpongs, 4 DSPPs, 3 merge-3d blocks, 4 DSCs, 1 WB, 4 interfaces.
- Perf limits are higher than 5.x parts: `max_bw_high = 16600000`, `min_core_ib = 4800000`.

Dependencies/integration:
- Uses `dpu_cdm_5_x`, `sdm845_vbif`, and shared `sc7180_*` QoS tables despite newer MDSS version.

Risks:
- Reg-DMA support is modeled only in `clk_ctrls`; command-path code must opt into it separately.
- Another dense topology where PP/merge/WB/INTF assignment correctness matters.

Study notes:
- This file is a primary 6.x reference for higher-end Snapdragon display hardware.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_2_sc7180.h`
Purpose: MDSS 6.2 catalog for SC7180, a small 6.x design with 1 VIG, 3 DMA-family SSPPs, 2 mixers, 1 DSPP, and WB support.

Important symbols/configuration:
- `has_dim_layer` and `has_idle_pc` are set, but there is no merge-3d/DSC modeling.
- Uses `sc7180_lm_sblk` and `*_MASK_NO_SDMA`.
- 3 CTLs only, 2 pingpongs, DP + DSI interfaces, 1 WB.

Dependencies/integration:
- Shares `dpu_cdm_5_x`, `sdm845_vbif`, `sdm845_dspp_sblk`, and `sdm845_pp_sblk`.

Risks:
- Small topology plus no LM_1 DSPP means some composition/color paths are unavailable despite the newer MDSS version.
- QoS `danger_lut_tbl` differs (`0xff` first entry), worth checking if perf tuning is under investigation.

Study notes:
- This is the compact 6.x baseline reused conceptually by SM6115/SM6350/QCM2290-class parts.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_3_sm6115.h`
Purpose: MDSS 6.3 catalog for SM6115, an even smaller 6.x design with a single VIG, single DMA, single mixer/pingpong/DSPP, and one DSI output.

Important symbols/configuration:
- `max_mixer_width = DEFAULT_DPU_LINE_WIDTH`, only one CTL.
- Uses `qcm2290_lm_sblk`, hinting at shared low-end LM layout.
- No WB, merge-3d, DSC, or DP interfaces are modeled.

Dependencies/integration:
- Uses `sdm845_vbif` and shared `sc7180_*` QoS tables despite the minimal hardware.

Risks:
- Extremely constrained topology makes catalog correctness critical; there is no alternate pathing.
- The combination of `DEFAULT_DPU_LINE_WIDTH` caps and 2160 max linewidth means width-related assumptions should be checked in callers.

Study notes:
- Good reference for the minimum viable modern DPU representation in this tree.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_4_sm6350.h`
Purpose: MDSS 6.4 catalog for SM6350, a midrange 6.x design with 1 VIG, 3 DMA-family SSPPs, 2 mixers, 1 DSPP, 1 DSC, 1 WB, and reg-DMA.

Important symbols/configuration:
- Introduces SoC-specific QoS table `sm6350_qos_linear_macrotile`.
- Pingpong array is `static struct` rather than `static const struct`, unlike nearly all peers.
- `maxlinewidth` on WB is only `1920`.
- Interface fetch lines are raised to `35`, matching higher prefill pressure.

Dependencies/integration:
- Uses `dpu_cdm_5_x`, `sdm845_vbif`, `sc7180_lm_sblk`, and `sdm845_*` DSPP/PP blocks.

Risks:
- Non-const `sm6350_pp[]` stands out and may be accidental unless runtime mutation is intended elsewhere.
- `danger_lut_tbl` is marked TODO/confirm, so perf tuning is explicitly provisional in this snapshot.

Study notes:
- This file is a good place to study how Qualcomm midrange parts add back selective features like DSC and reg-DMA without returning to flagship block counts.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_5_qcm2290.h`
Purpose: MDSS 6.5 catalog for QCM2290, a low-end part with a non-scaling VIG path and a very small DPU topology.

Important symbols/configuration:
- VIG uses `VIG_QCM2290_MASK` and `dpu_vig_sblk_noscale`, unlike qseed-based scalable VIGs.
- Only 1 VIG, 1 DMA, 1 mixer, 1 DSPP, 1 pingpong, 1 DSI interface.
- QoS table contains only one entry set (`qcm2290_qos_linear`).

Dependencies/integration:
- Final config omits CDM, WB, DSC, merge-3d, and DP entirely; it is among the smallest catalogs here.
- Still anchored on `sdm845_vbif` and `sdm845_dspp_sblk`.

Risks:
- No-scaler VIG is a meaningful functional limit; anything assuming qseed-based scaling support will fail here.
- `danger_lut_tbl`/`safe_lut_tbl` second and third entries are zeroed, reflecting a reduced QoS model.

Study notes:
- Best file in this set for seeing how far the common DPU schema can be reduced for entry-level hardware.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_9_sm6375.h`
Purpose: MDSS 6.9 catalog for SM6375, a low-end/midrange 6.x design similar to QCM2290/SM6115 but with DSC restored and higher bandwidth ceilings.

Important symbols/configuration:
- 1 VIG, 1 DMA, 1 mixer, 1 DSPP, 1 pingpong, 1 DSC, 1 DSI interface.
- LM uses `qcm2290_lm_sblk`; VIG uses `qseed3_3_0` no-SDMA block.
- QoS tables reuse `sm6350_qos_linear_macrotile`.

Dependencies/integration:
- Uses `sdm845_vbif` and `sc7180_qos_nrt`; structurally sits between QCM2290 and SM6350.

Risks:
- `lm_pair = 0` is an explicit zero rather than an enum like `LM_MAX`/none sentinel; callers must know whether zero means “no pair” or “LM_0”.
- Like SM6350, danger LUT is marked TODO/confirm in comments.

Study notes:
- This file is useful for studying incremental feature reintroduction on otherwise minimal display topologies.
