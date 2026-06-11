## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-params.c`
Purpose: V4L2 meta-output node for programming RKISP1 ISP parameters. It accepts either a fixed `struct rkisp1_params_cfg` layout or an extensible block-based `struct rkisp1_ext_params_cfg`, copies queued userspace buffers into private scratch memory, and applies them from ISR/pre/post-configure paths to hardware registers.

Important symbols and flow:
- `rkisp1_params_formats[]`, `rkisp1_params_get_format_info()`: expose `V4L2_META_FMT_RK_ISP1_PARAMS` and `V4L2_META_FMT_RK_ISP1_EXT_PARAMS`.
- Per-block writers implement most ISP modules: DPCC, BLS, LSC, FLT, BDM, SDG/GOC, CTK, AWB gain/meas, AEC, histogram, AFM, DPF, CPROC, IE, compand, WDR.
- `struct rkisp1_params_ops` selects ISP-version-specific implementations (`rkisp1_v10_params_ops` vs `rkisp1_v12_params_ops`) for LSC table packing, gamma-out, AWB/AEC/HST/AFM programming.
- Fixed-format application is split into `rkisp1_isp_isr_other_config()`, `rkisp1_isp_isr_lsc_config()`, and `rkisp1_isp_isr_meas_config()`. Extensible format uses `rkisp1_ext_params_handlers[]` plus group masks so LSC can be deferred until post-start.
- Queueing is standard vb2 meta-output: `buf_prepare` copies payload into `params_buf->cfg`; ISR consumes the head buffer and completes it with `sequence = frame_sequence + 1`.

Dependencies and integration:
- Depends heavily on register/mask macros from `rkisp1-regs.h` and types/helpers from `rkisp1-common.h`, plus media UAPI structs from `v4l2-isp.h`.
- Integrates with the ISP frame interrupt via `rkisp1_params_isr()`, with startup sequencing via `rkisp1_params_pre_configure()` and `rkisp1_params_post_configure()`, and with V4L2 control exposure via `RKISP1_CID_SUPPORTED_PARAMS_BLOCKS`.
- Extensible blocks are feature-gated through `params->rkisp1->info->features`.

Risks:
- Several mode setters preserve unrelated enable bits by read/modify/write, which is necessary but makes correctness sensitive to exact masks.
- `rkisp1_dpf_config()` uses `rkisp1_param_set_bits()` on `RKISP1_CIF_ISP_DPF_MODE`; flags that should be cleared on reconfiguration are not explicitly cleared here, so stale DPF mode bits can persist.
- `rkisp1_hst_enable_v10()` and `rkisp1_hst_enable_v12()` compute a new mode value, then call `rkisp1_param_set_bits()` instead of a plain write; that OR-based update may fail to clear the previous histogram mode.
- `rkisp1_params_pre_configure()` unconditionally sets histogram enable bits through the v10 register constant `RKISP1_CIF_ISP_HIST_PROP_V10`, even though v12 has separate histogram control registers; this is worth auditing.
- Extensible block walking trusts prior validation for block size/type safety; local iteration does not guard against malformed `header.size` or out-of-range `header.type`.

Study notes:
- This file is the main “ISP tuning application” layer, not just plumbing.
- The block-group split is important: LSC programming can require the ISP to be fully enabled first.
- `enabled_blocks` tracks enable/disable state only for extensible blocks, so behavior differs slightly between fixed and extensible formats.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-regs.h`
Purpose: register/bitfield ABI header for RKISP1. It defines the driver’s MMIO contract: control bits, packing/unpacking macros, hardware limits, and absolute register offsets for ISP, resizers, DMA/MI, MIPI, histogram, AFM, LSC, DPF, DPCC, WDR, compand, and related blocks.

Important symbols/configuration:
- Control/mode bits such as `RKISP1_CIF_ISP_CTRL_*`, `RKISP1_CIF_DUAL_CROP_*`, `RKISP1_CIF_RSZ_CTRL_*`, `RKISP1_CIF_ISP_*_ENA`.
- Value packing helpers used directly by programming code: `RKISP1_CIF_ISP_LSC_TABLE_DATA_V10/V12`, `RKISP1_CIF_ISP_GAMMA_VALUE_V12`, `RKISP1_CIF_ISP_HIST_WEIGHT_SET_*`, `RKISP1_CIF_ISP_AWB_GAIN_R_SET`, `RKISP1_CIF_ISP_AFM_WINDOW_X/Y`, `FIELD_PREP` masks for WDR.
- Hardware geometry limits and table sizes for AE/AWB/HST/LSC/DPF.
- Register base maps, e.g. `RKISP1_CIF_ISP_BASE`, `RKISP1_CIF_MI_BASE`, `RKISP1_CIF_ISP_LSC_BASE`, `RKISP1_CIF_ISP_HIST_BASE_V10/V12`.

Dependencies and integration:
- Included by implementation files such as `rkisp1-params.c`, `rkisp1-resizer.c`, and `rkisp1-stats.c`.
- Encodes version split in-place: many v10/v12 register aliases coexist in the same header.

Risks:
- This file is effectively a hardware ABI surface; wrong masks or offsets silently corrupt programming across the whole driver.
- Names are not uniformly versioned; code must choose the correct v10/v12 constant explicitly.
- Some macros represent enable bits, some full field encoders, and some “reserved” masks; misuse is easy if callers assume a uniform convention.

Study notes:
- When reading driver logic, this header is the map from semantic operations to raw MMIO.
- The v10/v12 differences visible here explain most function-pointer indirection in params/stats code.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-resizer.c`
Purpose: V4L2 subdevice for RKISP1 mainpath/selfpath resizers. It manages pad formats/crop state, programs optional dual-crop hardware, and configures scaler ratios/LUT/shadow updates when streaming starts or stops.

Important symbols and flow:
- `rkisp1_rsz_yuv_src_formats[]` constrains resizer-supported YUV source codes to YUV422 and YUV420, with chroma subsampling divisors.
- `struct rkisp1_rsz_config` plus `rkisp1_rsz_config_mp/sp` encode path-specific size limits and dual-crop register mappings.
- `rkisp1_dcrop_config()` programs crop registers unless the crop matches the full sink frame; `rkisp1_dcrop_disable()` clears mode bits and triggers sync/async shadow update.
- `rkisp1_rsz_config()` derives luma/chroma input/output sizes from sink crop and src format, disables the scaler for Bayer input, and only enables scaling when either luma or chroma dimensions change.
- `rkisp1_rsz_s_stream()` chooses synchronous vs asynchronous shadow updates based on whether the sibling path is already streaming.

Dependencies and integration:
- Depends on `rkisp1-common.h` helpers such as `rkisp1_mbus_info_get_by_code()`, `rkisp1_cap_enum_mbus_codes()`, `rkisp1_sd_adjust_crop()`, and feature checks like `rkisp1_has_feature(..., DUAL_CROP)` / `SELF_PATH`.
- Exposes two media pads and participates in pipeline negotiation between ISP output and capture nodes.

Risks:
- `rkisp1_rsz_calc_ratio()` divides by `(len - 1)`; correctness relies on caller-enforced minimum dimensions staying above 1.
- Selfpath sink format is hard-forced to `MEDIA_BUS_FMT_YUYV8_2X8`; userspace assumptions about broader sink-format support would be wrong.
- `rkisp1_rsz_init_state()` uses local variable names `sink_fmt`/`src_fmt` opposite to the pad it fetches first; behavior is still coherent, but the code is easy to misread during maintenance.
- Dual-crop is intentionally disabled for mainpath Bayer and on hardware without `DUAL_CROP`; format/crop behavior therefore varies materially by path and feature set.

Study notes:
- The scaler is used both for resize and for YUV subsampling conversion.
- Shadow-update timing is a key hardware detail: when both paths run, register updates may need asynchronous application to avoid disturbing the active sibling path.

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-stats.c`
Purpose: V4L2 meta-capture node for RKISP1 3A statistics. It queues userspace buffers, gathers hardware measurements in the ISP ISR, writes them into a `struct rkisp1_stat_buffer`, and completes the capture buffer with frame sequence and timestamp.

Important symbols and flow:
- Fixed format only: `V4L2_META_FMT_RK_ISP1_STAT_3A`, buffer size `sizeof(struct rkisp1_stat_buffer)`.
- vb2 queue is `V4L2_BUF_TYPE_META_CAPTURE`, with 2..8 buffers and vmalloc-backed memory.
- Version-specific readers are selected via `rkisp1_v10_stats_ops` / `rkisp1_v12_stats_ops` for AWB, AEC, and histogram extraction.
- `rkisp1_stats_send_measurement()` consumes one queued buffer and conditionally fills AWB, AFM, AE+BLS, and histogram sections according to `isp_ris`.
- `rkisp1_stats_isr()` clears measurement interrupts, checks for residual MIS bits, increments `rkisp1->debug.stats_error` on mismatch, and sends one measurement buffer.

Dependencies and integration:
- Shares register definitions with `rkisp1-regs.h` and operational state with `rkisp1_device`.
- Measurement content depends on ISP blocks being enabled/configured by the params path.

Risks:
- `rkisp1_stats_send_measurement()` does not clear `struct rkisp1_stat_buffer` before OR-ing `meas_type` and writing partial sections; stale bits/data from prior reuse can leak into the next stats payload when not all measurement sources fire.
- `rkisp1_stats_register()` does not check the return value of `rkisp1_stats_init_vb2_queue()`, so vb2 queue initialization failure could go unnoticed here.
- Comments in AWB readers mention concurrent access concerns; the code assumes hardware statistics are stable when read in ISR context, but there is no explicit snapshot buffer at this layer.
- `rkisp1_stats_vb2_stop_streaming()` manually drains at most `RKISP1_ISP_STATS_REQ_BUFS_MAX` entries instead of walking until empty.

Study notes:
- Stats delivery is opportunistic: no free buffer means that frame’s measurements are dropped.
- Version differences are small compared with params.c; this file is mostly register unpacking and queue plumbing.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Kconfig`
Purpose: Kconfig entry for the Rockchip video decoder driver.

Important configuration:
- `config VIDEO_ROCKCHIP_VDEC` is `tristate`, gated by `ARCH_ROCKCHIP || COMPILE_TEST` and `VIDEO_DEV`.
- It selects core media dependencies needed by a mem2mem decoder stack: `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `V4L2_H264`, and `V4L2_VP9`.
- Help text states the module name is `rockchip-vdec`.

Integration role:
- This is the build-time feature switch that pulls in the whole `rkvdec` directory.
- Codec selections visible here indicate H.264 and VP9 userspace API exposure; HEVC support may exist in sources but is not separately selected in this file.

Risks:
- Build availability is architecture-gated; non-Rockchip testing relies on `COMPILE_TEST`.
- Selected symbols imply both contiguous DMA and vmalloc helpers are required by the implementation.

Study notes:
- This file defines only enablement and dependency shape, not runtime behavior.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/Makefile`
Purpose: object list for the `rockchip-vdec` kernel module.

Important symbols/configuration:
- `obj-$(CONFIG_VIDEO_ROCKCHIP_VDEC) += rockchip-vdec.o` ties module build to the Kconfig symbol.
- `rockchip-vdec-y` aggregates the implementation units: core (`rkvdec.o`, `rkvdec-rcb.o`, `rkvdec-cabac.o`) plus codec/backend files for H.264, HEVC, VP9, and VDPU381/VDPU383 variants.

Integration role:
- Establishes link composition for the final decoder module.
- The split suggests a shared core with codec-specific frontends and hardware-generation-specific backends.

Risks:
- Build/link coverage depends on every listed compilation unit remaining compatible; this file is the first place variant skew shows up.
- HEVC backend objects are always compiled with the module even though the Kconfig snippet shown explicitly selects only H.264 and VP9 helper APIs.

Study notes:
- Use this file as the quick inventory of decoder feature slices before opening implementation files.
