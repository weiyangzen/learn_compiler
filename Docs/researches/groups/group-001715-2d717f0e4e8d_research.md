## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.c`
- Purpose: layer-mixer hardware driver for output sizing, border color, blend-stage programming, alpha routing, MISR capture, and per-generation init of LM ops.
- Important symbols: `_stage_offset()` maps `enum dpu_stage` to catalog-defined register windows; `dpu_hw_lm_setup_out()` programs `LM_OUT_SIZE` and split-left/right via `BIT(31)` in `LM_OP_MODE`; three blend setup paths exist for pre-v4, v4+, and v12+ (`setup_blend_config*`), mainly differing in alpha packing and register layout.
- v12+ specifics: border color uses 10-bit channel masks and moved registers; alpha-out changes from global `LM_OP_MODE` programming to per-stage `LM_BLEND0_OP BIT(30)` in `dpu_hw_lm_setup_color3_v12()`; blendstage source routing is explicit through `LM_BG_SRC_SEL_V12` and `LM_BLEND0_FG_SRC_SEL_V12`.
- Dependencies: relies on catalog data (`dpu_lm_cfg`, `dpu_lm_sub_blks`, `features`), register helpers from `dpu_hw_util.h`, common MISR helpers in `dpu_hw_util.c`, and enums/constants from `dpu_hw_mdss.h`.
- Integration role: `dpu_hw_lm_init()` is the version switchboard used by higher display code to bind the correct function table for each mixer instance; LM objects are later consumed by KMS/CRTC composition paths.
- Risks/study notes: `_set_staged_sspp()` only recognizes DMA0-5 and VIG0-3 as valid routed inputs, so RGB/CURSOR sources are not handled here; invalid stage or pipe mappings fail with `-EINVAL`; v12 blendstage reset semantics depend on magic reset value `0x0000c0c0`, worth tracing against hardware docs.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.h`
- Purpose: public LM interface and state container definitions.
- Important symbols: `struct dpu_hw_mixer_cfg` carries output geometry and right-mixer split flag; `struct dpu_hw_lm_ops` exposes mixer-out, blend, alpha-out, blendstage, border color, and MISR hooks; `struct dpu_hw_mixer` stores register map, catalog pointers, ops, and cached config.
- Dependencies: imports shared hardware types from `dpu_hw_mdss.h` and `dpu_hw_util.h`; forward-declares `dpu_hw_stage_cfg`.
- Integration role: common contract between low-level LM implementation and the rest of DPU composition code.
- Risks/study notes: ops are version-optional by design, so callers must tolerate NULL entries for unsupported functions like blendstage clearing on older cores.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_mdss.h`
- Purpose: central DPU/MDSS type catalog for enums, small shared structs, blend bitfields, geometry limits, and debug masks.
- Important symbols: hardware block enums (`dpu_hw_blk_type`, `dpu_sspp`, `dpu_lm`, `dpu_pingpong`, etc.); stage and plane constants like `PIPES_PER_STAGE`; blend-op bit definitions (`DPU_BLEND_*`); payload structs such as `dpu_hw_fmt_layout`, `dpu_csc_cfg`, `dpu_mdss_color`, `dpu_hw_tear_check`, and `dpu_hw_pp_vsync_info`.
- Dependencies: includes `msm_drv.h` and `disp/mdp_format.h`; many other DPU files depend on these enums matching catalog/register expectations.
- Integration role: this header is the shared ABI inside the DPU driver subtree; it standardizes how blocks are identified and how configuration data is passed around.
- Risks/study notes: enum numeric values matter because several files derive hardware indices from them (`PINGPONG_0`, `SSPP_DMA0`, etc.); accidental renumbering would silently break register programming.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.c`
- Purpose: minimal driver for merge-3d block setup and allocation.
- Important symbols: `dpu_hw_merge_3d_setup_3d_mode()` disables both `MERGE_3D_MODE` and `MERGE_3D_MUX` for `BLEND_3D_NONE`, otherwise enables mode bit 0 and encodes `(mode_3d - 1) << 1`.
- Dependencies: catalog entry `dpu_merge_3d_cfg`, register helpers, and `enum dpu_3d_blend_mode` from `dpu_hw_mdss.h`.
- Integration role: exposes one operation through `_setup_merge_3d_ops()` and returns a devres-managed context from `dpu_hw_merge_3d_init()`.
- Risks/study notes: the enable path writes only `MERGE_3D_MODE`, not `MERGE_3D_MUX`; either mux defaults are assumed or configuration is incomplete elsewhere.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.h`
- Purpose: interface/header for merge-3d hardware contexts.
- Important symbols: `struct dpu_hw_merge_3d_ops` currently exposes only `setup_3d_mode`; `struct dpu_hw_merge_3d` holds base block, reg map, catalog pointer, and ops.
- Dependencies: relies on catalog, MDSS enums, and utility types.
- Integration role: thin type boundary used by pingpong or higher composition code when a merge-3d block is attached.
- Risks/study notes: very small surface area suggests most behavior is hardwired or handled elsewhere; future feature growth would likely expand this ops table.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.c`
- Purpose: pingpong block driver covering tear-check, autorefresh, dither, and DSC-related controls, with version-gated feature enablement.
- Important symbols: `dpu_hw_pp_enable_te()` programs all tear-check timing registers and enables `PP_TEAR_CHECK_EN`; `dpu_hw_pp_disable_autorefresh()` disables external TE, clears autorefresh, polls `wr_ptr_line_count`, then restores TE; dither uses a compact `dither_depth_map[]` and writes a 4-bit matrix packing loop.
- Version gating: tear-check/autorefresh ops only exist for core `< 5`; DSC setup/enable/disable only for core `< 7`; dither only for core `>= 3`.
- Dependencies: uses `dpu_hw_tear_check` and `dpu_hw_pp_vsync_info` structs from `dpu_hw_mdss.h`, timeouts from `dpu_kms.h`, tracepoints from `dpu_trace.h`, and sub-block offsets from `dpu_pingpong_cfg`.
- Integration role: provides timing-critical panel support for command-mode displays and older DSC hookup; initialized per catalog pingpong block.
- Risks/study notes: `dither_depth_map` indexes are taken directly from cfg bitdepth values with no bounds checks; `disable_autorefresh()` busy-waits with time-based polling and depends on accurate `vdisplay`; only older cores get TE ops, so callers must guard for NULL function pointers.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.h`
- Purpose: pingpong public API and dither configuration definitions.
- Important symbols: `struct dpu_hw_dither_cfg` holds bitdepths, temporal enable, and a 16-entry matrix; `struct dpu_hw_pingpong_ops` includes tear-check, autorefresh, dither, and DSC hooks; `struct dpu_hw_pingpong` carries optional `merge_3d` linkage.
- Dependencies: catalog, MDSS shared types, and util types.
- Integration role: common contract used by encoder/CRTC code to control per-pingpong panel timing behavior.
- Risks/study notes: many ops are optional by hardware generation; `merge_3d` association is stored but not configured here.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.c`
- Purpose: main SSPP/source-pipe hardware programming for format, addresses, rectangles, pixel extension, CSC, scaler, QoS, CDP, multirect, debugfs, and per-core init.
- Important symbols: `dpu_hw_sspp_setup_format()` selects REC0/REC1 register banks, handles UBWC fetch config, and delegates detailed packing to `dpu_hw_setup_format_impl()`; `dpu_hw_sspp_setup_sourceaddress()` has special address/stride packing rules for solo vs multirect rect0/rect1; `_setup_layer_ops()` assigns ops based on feature bits and core version.
- Dependencies: tightly coupled to catalog feature bits (`DPU_SSPP_*`), `qcom_ubwc_cfg_data`, `msm_format`, shared helpers in `dpu_hw_util.c`, and debugfs support in `dpu_kms.c`.
- Integration role: this is the core per-plane hardware backend; `dpu_plane.c` calls these ops during atomic update to program fetch, format, scaling, QoS, and cache policy.
- Risks/study notes: `dpu_hw_sspp_setup_pe_config()` writes `SSPP_SW_PIX_EXT_C3_TB` from `lr_pe[3]` instead of `tb_pe[3]`, which looks suspicious; UBWC handling branches on encoder version up to `UBWC_6_0` and warns once on unknown versions; multirect programming assumes rect pairing semantics that higher layers must honor.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.h`
- Purpose: SSPP public types, flags, per-pipe ops, and shared inline helpers.
- Important symbols: format/rotation flags like `DPU_SSPP_FLIP_LR`, `DPU_SSPP_ROT_90`, `DPU_SSPP_SOLID_FILL`; multirect enums; `struct dpu_hw_pixel_ext`, `dpu_sw_pipe_cfg`, `dpu_sw_pipe`; `struct dpu_hw_sspp_ops`; inline `dpu_hw_setup_rects_impl()`.
- Dependencies: catalog, MDSS shared types, utility layer, and `dpu_formats.h`.
- Integration role: the header used by plane code to describe software pipes and by backend implementations to expose programmable capabilities.
- Risks/study notes: `PIPES_PER_PLANE` comes indirectly from `dpu_hw_mdss.h`, so plane/SSPP logic assumes the same fixed topology; API exposes many optional ops that are feature-dependent.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp_v13.c`
- Purpose: v13+ SSPP implementation adapting the generic SSPP logic to the newer common/REC register map.
- Important symbols: `dpu_hw_sspp_calculate_rect_off()` chooses `sspp_rec0_blk.base` or `sspp_rec1_blk.base`; v13 wrappers translate to REC-local register offsets for format, rects, source address, solid fill, CDP, QoS, and clock force.
- Dependencies: reuses generic helpers from `dpu_hw_sspp.h` and `dpu_hw_util.c`; requires catalog-provided REC block bases.
- Integration role: `dpu_hw_sspp_init()` dispatches here for `core_major_ver >= 13`, keeping higher layers on the same ops contract.
- Risks/study notes: v13 source-address packing differs from older code by always writing all plane addresses within the selected REC block; QoS programming uses a different common register window, so mixed-version assumptions would be wrong.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.c`
- Purpose: top-level MDP block driver for split display, clock force control, danger/safe status reads, watchdog/vsync routing, DP PHY mapping, and HDMI/DP audio select.
- Important symbols: `dpu_hw_setup_split_pipe()` programs lower/upper split control plus `SPLIT_DISPLAY_EN`; `dpu_hw_setup_vsync_sel()` updates per-pingpong source fields in `MDP_VSYNC_SEL` and may arm watchdog timers; `dpu_hw_dp_phy_intf_sel()` encodes interface-to-PHY mapping with `FIELD_PREP`.
- Version gating: vsync setup differs for `<5` and `<8`; DP PHY selection appears only for `>=5`; audio select only for core 4 or 5.
- Dependencies: top-register offsets from `dpu_hwio.h`, clock control definitions from catalog, and shared status structs from `dpu_hw_top.h`.
- Integration role: `dpu_kms_hw_init()` instantiates this object and later uses it for platform-specific setup like SC8180X DP PHY routing.
- Risks/study notes: `pp_offset` table in `dpu_hw_setup_vsync_sel()` is hardcoded and only covers a small pingpong range; unsupported `ppnumber` entries are silently skipped.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_top.h`
- Purpose: top-block API/types for split display, traffic shaper, danger/safe status, vsync source selection, and DP PHY routing.
- Important symbols: `traffic_shaper_cfg`, `split_pipe_cfg`, `dpu_danger_safe_status`, `dpu_vsync_source_cfg`, `enum dpu_dp_phy_sel`, and `struct dpu_hw_mdp_ops`.
- Dependencies: catalog, MDSS enums, and utility types.
- Integration role: defines the callable surface used by KMS and other blocks to program top-level shared DPU state.
- Risks/study notes: `setup_traffic_shaper` exists in the ops table but is not implemented in the visible `dpu_hw_top.c`, implying either dead API surface or implementation elsewhere.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.c`
- Purpose: shared low-level helpers for register IO/logging, scaler programming, CSC setup, QoS LUT writes, MISR control, CDP setup, and clock-force toggling, plus static CSC presets.
- Important symbols: `dpu_reg_write()/dpu_reg_read()` wrap relaxed MMIO and conditional debug logging; `dpu_hw_setup_scaler3()` programs QSEED3/QSEED3Lite state including phase, preload, optional detail enhancer, and LUT uploads; `dpu_hw_csc_setup()` converts S15.16 matrix coefficients to packed hardware format; `dpu_hw_collect_misr()` validates enable/status bits before reading signature.
- Dependencies: consumed broadly by LM, SSPP, WB, and top-level blocks; uses `msm_format` feature predicates and catalog-derived clock-control definitions.
- Integration role: foundational utility layer for register packing logic that would otherwise be duplicated per block.
- Risks/study notes: LUT upload paths assume caller-provided lengths exactly match hardware expectations; scaler op-mode assembly changes with scaler version (`0x1002` vs later); `dpu_hw_clk_force_ctrl()` returns whether the clock was previously not forced, which callers use to decide if they should undo the force-on.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.h`
- Purpose: declarations and shared data structures for hardware helpers.
- Important symbols: `struct dpu_hw_blk_reg_map`, opaque `dpu_hw_blk`, scaler/detail-enhancer config structs, DRM-facing scaler/pixel-ext structs, `dpu_hw_qos_cfg`, register access macros `DPU_REG_WRITE/READ`, MISR constants, watchdog load macro, and exported CSC preset symbols.
- Dependencies: includes IO, slab, MDSS shared types, and catalog types.
- Integration role: this is the helper ABI between most DPU hardware block implementations.
- Risks/study notes: many structs here are effectively internal ABI across the DPU subtree; field layout changes would ripple through plane, SSPP, and scaler setup code.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.c`
- Purpose: VBIF hardware driver for outstanding transaction limits, halt control, QoS remap, memory type, error clearing, and write-gather enable.
- Important symbols: `dpu_hw_set_limit_conf()` and `dpu_hw_get_limit_conf()` pack 8-bit per-XIN limits into grouped registers; `dpu_hw_set_qos_remap()` updates both RP and level remap tables; `dpu_hw_clear_errors()` reads pending/source error latches then clears combined bits.
- Dependencies: catalog feature bit `DPU_VBIF_QOS_REMAP`, register helpers, and `MAX_XIN_COUNT` from catalog headers.
- Integration role: instantiated by `dpu_kms_hw_init()` and later driven indirectly by plane/VBIF policy code (`dpu_vbif_*` helpers).
- Risks/study notes: `dpu_hw_vbif_init()` sets `blk_addr = addr` directly rather than `addr + cfg->base`, so caller must pass the VBIF base-mapped window already aligned; `set_mem_type()` supports only 16 XIN bitfields across two registers.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.h`
- Purpose: VBIF public ops and context types.
- Important symbols: `struct dpu_hw_vbif_ops` exposes limit, halt, QoS remap, memtype, error clear, and write-gather control; `struct dpu_hw_vbif` stores only register map, catalog pointer, and ops.
- Dependencies: catalog, MDSS shared types, util layer.
- Integration role: narrow contract used by higher VBIF management code and KMS init.
- Risks/study notes: no base `dpu_hw_blk` wrapper here, unlike many other blocks; that suggests VBIF is managed more as a singleton service than a generic sub-block.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.c`
- Purpose: writeback block driver for destination address/format programming, ROI, QoS/CDP, pingpong binding, and clock force control.
- Important symbols: `dpu_hw_wb_setup_format()` assembles output format/pack pattern/strides and writes `WB_OUT_SIZE`; `dpu_hw_wb_roi()` separately programs full image size and ROI window; `dpu_hw_wb_bind_pingpong_blk()` maps pingpong IDs into `WB_MUX`, with special encodings for CWB pingpongs.
- Version gating: QoS LUT path switches to common v13 helper at core `>= 13`; pingpong bind exists for core `>= 5`; clock force control for `>= 9`.
- Dependencies: `msm_format`, shared QoS/CDP helpers, `dpu_hw_wb_cfg`, and WB feature bits from catalog.
- Integration role: writeback encoder paths use this block to emit captured/composited frames into memory.
- Risks/study notes: `WB_DST_YSTRIDE1` is defined twice with the same value, harmless but sloppy; `crop` exists in `dpu_hw_wb_cfg` but is not consumed in this file; format setup initializes several locals (`write_config`, `opmode`, `dst_addr_sw`) to zero without visible feature use.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.h`
- Purpose: writeback public API and per-job config struct.
- Important symbols: `struct dpu_hw_wb_cfg` carries destination layout, interface mode, ROI, and crop; `struct dpu_hw_wb_ops` exposes output address/format, ROI, QoS, CDP, clock force, and pingpong binding; `struct dpu_hw_wb` holds reg map, id, caps, and ops.
- Dependencies: catalog, MDSS shared types, top/util helpers, and pingpong enums.
- Integration role: common contract between writeback management code and the WB hardware backend.
- Risks/study notes: like other block APIs, several ops are conditionally populated by hardware generation and feature bits.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hwio.h`
- Purpose: raw top-level register offsets and bitfield macros for MDP/DPU IO space.
- Important symbols: interrupt/status registers, split-display control registers, danger/safe status, watchdog timer control/load registers, `MDP_VSYNC_SEL`, `HDMI_DP_CORE_SELECT`, and `MDP_DP_PHY_INTF_SEL` masks.
- Dependencies: includes `dpu_hw_util.h` for shared bit helpers and types.
- Integration role: used directly by `dpu_hw_top.c`, snapshot logic, and potentially other low-level code when programming top registers.
- Risks/study notes: this file is pure register metadata; correctness depends entirely on SoC generation matching these offsets, so mixed use with non-top base addresses would be catastrophic.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.c`
- Purpose: main DPU KMS driver implementation for probe/init, DRM object creation, runtime PM, display enumeration, debugfs, snapshots, MMU/VM setup, and commit/vblank orchestration.
- Important symbols: `dpu_kms_hw_init()` is the central bring-up path that reads the catalog from DT match data, maps MMU/UBWC/VBIF resources, initializes RM/top/VBIF/IRQ/perf, creates DRM objects, and seeds VBIF memtypes; `_dpu_kms_setup_displays()` builds DSI/DP/HDMI/WB encoders/connectors; `kms_funcs` wires the driver into MSM KMS callbacks.
- Debug/ops: debugfs includes hardware log mask, danger/safe status, VBIF/IRQ hooks, and per-SSPP register dumps; snapshot support walks catalog blocks and captures their MMIO windows.
- Dependencies: large integration hub pulling in DRM core, MSM KMS infrastructure, UBWC, RM, encoder/crtc/plane/writeback code, hardware block init functions, and DT match tables for many Qualcomm SoCs.
- Integration role: owns the lifetime of `struct dpu_kms`, global atomic state, runtime PM clock handling, and the bridge from platform device to DRM modeset objects.
- Risks/study notes: behavior is heavily version- and catalog-dependent; writeback initialization hardcodes `WB_2` as the only exposed DPU WB instance; DP PHY programming for SC8180X is hardcoded in software rather than data-driven; several debugfs reads temporarily resume runtime PM, so power-state assumptions matter.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.h`
- Purpose: shared KMS driver definitions, macros, and the top-level `struct dpu_kms`/global state types.
- Important symbols: logging macros `DPU_DEBUG`, `DPU_ERROR`; `struct dpu_kms` aggregates catalog, UBWC config, MMIO, RM, perf, VBIF/MDP objects, clocks, runtime PM state, and ICC paths; `struct dpu_global_state` maps hardware resources to active CRTC IDs for atomic reservation.
- Dependencies: MSM DRM/KMS/MMU headers plus many DPU block headers.
- Integration role: central header consumed across the DPU subtree for accessing KMS-wide services and global atomic resource tracking.
- Risks/study notes: `dpu_global_state` array dimensions are derived from enum ranges, so enum ordering in `dpu_hw_mdss.h` is part of the internal contract.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.c`
- Purpose: DRM plane implementation for DPU, including atomic checking, bandwidth/clock estimation, virtual-plane resource assignment, multirect decisions, color fill, CSC/scaler setup, QoS/OT/VBIF programming, and hardware flush/update.
- Important symbols: `_dpu_plane_calc_bw()` and `_dpu_plane_calc_clk()` derive per-plane fetch bandwidth and core clock pressure; `dpu_plane_split()` clips a plane against mixer regions and may split each stage into left/right pipe configs; `dpu_plane_virtual_assign_resources()` and helpers decide SSPP allocation and multirect sharing in virtual-plane mode; `dpu_plane_sspp_atomic_update()` is the main per-commit programming path.
- Dependencies: depends on `dpu_hw_sspp` ops, `dpu_kms` perf/catalog/RM state, DRM plane helpers, `msm_format`, VBIF helpers, and common CSC presets from `dpu_hw_util.c`.
- Integration role: this is where abstract DRM plane state becomes concrete SSPP programming, QoS policy, OT limits, and multirect topology for the hardware backend.
- Risks/study notes: resource assignment logic is intricate and version/feature sensitive; multirect sharing requires strict geometry/format constraints and may reuse adjacent plane SSPPs; inline rotation is accepted only when the catalog advertises it and format constraints pass; color-fill uses an internal ABGR8888 format and bypasses most normal QoS/update work.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.h`
- Purpose: plane-specific state extension and exported plane helpers.
- Important symbols: `struct dpu_plane_state` extends DRM plane state with `pipe[]`, `pipe_cfg[]`, assigned `stage`, QoS-remap flag, pending flag, computed bandwidth/clock, dirtyfb requirement, and resolved memory layout; declarations for flush, error injection, plane init, danger signal control, and plane resource assignment.
- Dependencies: DRM CRTC types plus KMS/MDSS/SSPP headers.
- Integration role: shared contract between KMS/CRTC resource management and the DRM plane implementation.
- Risks/study notes: `PIPES_PER_PLANE` sizing bakes in the current multirect/stage topology; pending-state tracking is software-only and must stay aligned with commit/flush ordering.
