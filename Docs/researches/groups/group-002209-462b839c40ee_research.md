## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.c`
- Purpose: manages per-context RCB (Rows/Cols Buffer) scratch allocations for Rockchip decoders, including sizing, allocation, address/size lookup, and teardown.
- Important symbols: `struct rkvdec_rcb_config` owns an array of `struct rkvdec_aux_buf`; `rkvdec_rcb_size()` computes each buffer from `rcb_size_info.multiplier` and width/height axis; public accessors are `rkvdec_rcb_buf_dma_addr()`, `rkvdec_rcb_buf_size()`, `rkvdec_rcb_buf_count()`.
- Dependencies/integration: used from `rkvdec_start_streaming()`/`rkvdec_stop_streaming()` in `rkvdec.c`; prefers SRAM via `gen_pool_dma_zalloc_align()`, optionally IOMMU-maps SRAM virtual addresses, and falls back to `dma_alloc_coherent()`.
- Risks/study notes: ID accessors do no bounds checking; size alignment changes when an IOMMU is present; cleanup logic depends on `cfg->rcb_count` only counting fully initialized buffers, which is why `cfg->rcb_count += 1` happens after per-buffer success.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-rcb.h`
- Purpose: small public interface for the RCB allocator used by decoder backends and the core driver.
- Important symbols: `enum rcb_axis` selects width vs. height sizing; `struct rcb_size_info { u8 multiplier; enum rcb_axis axis; }` is the variant-provided sizing table.
- Dependencies/integration: consumers pass `struct rkvdec_ctx *`; allocation policy and memory ownership stay hidden in `rkvdec-rcb.c`.
- Risks/study notes: the header exposes count/address/size by integer ID only, so callers must stay synchronized with variant register layouts and `rcb_sizes[]` ordering.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-regs.h`
- Purpose: register map and packed register-layout structs for the older/common RKVDEC block, especially the VP9 path and shared interrupt/common registers.
- Important symbols: `RKVDEC_REG_INTERRUPT`, interrupt/status bit macros, mode constants `RKVDEC_MODE_{HEVC,H264,VP9}`, and packed structs `rkvdec_common_regs`, `rkvdec_h26x_regs`, `rkvdec_vp9_regs`, wrapped by `struct rkvdec_regs`.
- Dependencies/integration: included by `rkvdec-vp9.c` and the core driver; `rkvdec_vp9.c` fills these structs in memory and bulk-writes them with `rkvdec_memcpy_toio()`.
- Risks/study notes: this file is ABI-sensitive hardware description code; packed bitfields assume the kernel/compiler layout matches hardware expectations, so changes here are high risk even if they look cosmetic.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-h264.c`
- Purpose: VDPU381-specific stateless H.264 backend that validates SPS, builds hardware-private parameter tables, programs registers, and starts decode.
- Important symbols: hardware-facing SPS/PPS packet structs (`rkvdec_sps`, `rkvdec_pps`, `rkvdec_sps_pps`), `struct rkvdec_h264_priv_tbl` (CABAC table, scaling list, param sets, RPS), `struct rkvdec_h264_ctx`, and backend ops `rkvdec_vdpu381_h264_fmt_ops`.
- Dependencies/integration: consumes V4L2 H.264 controls, common helpers from `rkvdec-h264-common.h`, CABAC data from `rkvdec-cabac.h`, RCB addresses from `rkvdec-rcb.h`, and register definitions from `rkvdec-vdpu381-regs.h`; wired into `vdpu381_coded_fmts[]` in `rkvdec.c`.
- Risks/study notes: private table layout is hardware ABI; `assemble_hw_pps()` relies on PPS ID indexing into a 256-entry array; `config_registers()` hardwires many stride/timeout/address rules, so study it alongside the register header to understand how decoded buffers, COLMV storage, RCBs, CABAC, scaling lists, and RPS are connected.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-hevc.c`
- Purpose: VDPU381-specific HEVC backend that marshals V4L2 SPS/PPS/scaling/RPS state into the hardware format and launches frame-based decode.
- Important symbols: packed SPS/PPS/tile packet structs (`rkvdec_hevc_sps`, `rkvdec_hevc_pps`, `rkvdec_sps_pps_packet`), `struct rkvdec_hevc_priv_tbl`, `set_ref_valid()`, `rkvdec_hevc_validate_sps()`, and `rkvdec_vdpu381_hevc_fmt_ops`.
- Dependencies/integration: uses HEVC common helpers for scaling lists, tile computations, RPS assembly, and reference-buffer lookup; registers are defined in `rkvdec-vdpu381-regs.h`; selected via `vdpu381_coded_fmts[]`.
- Risks/study notes: the backend explicitly tolerates missing SPS long/short-term RPS controls by warning and decoding anyway, with a comment that output may be wrong; `set_ref_valid()` only handles IDs 0..14 because the register bitfield exposes 15 validity bits, so the DPB/register contract is worth checking carefully.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-regs.h`
- Purpose: packed register description for VDPU381, split into common, codec-parameter, common-address, codec-address, and high-POC blocks.
- Important symbols: offset macros (`OFFSET_*`), mode constants `VDPU381_MODE_*`, timeout constants, linkless start/status register macros, and packed register structs such as `rkvdec_vdpu381_regs_common`, `rkvdec_vdpu381_regs_common_addr`, `rkvdec_vdpu381_regs_h264_params`, `rkvdec_vdpu381_regs_hevc_params`.
- Dependencies/integration: filled by `rkvdec-vdpu381-h264.c` and `rkvdec-vdpu381-hevc.c`, then copied into MMIO windows with `rkvdec_memcpy_toio()`.
- Risks/study notes: `rcb_base[10]` matches the VDPU381 variant’s 10 RCB sizing entries; as with other register headers, field order, widths, and packing are effectively part of the hardware ABI.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-h264.c`
- Purpose: VDPU383-specific H.264 backend with a different private PPS/SPS packet format and a different register/link-start sequence than VDPU381.
- Important symbols: enlarged `struct rkvdec_pps` embeds field-order counts and DPB bitmasks; helpers `set_field_order_cnt()` and `set_dec_params()` pre-expand DPB state; `struct rkvdec_h264_ctx` carries `struct vdpu383_regs_h26x`; ops are exported as `rkvdec_vdpu383_h264_fmt_ops`.
- Dependencies/integration: depends on H.264 common helpers, CABAC tables, RCB allocator, and `rkvdec-vdpu383-regs.h`; `config_registers()` writes both RCB address and size because VDPU383 expects `rcb_info[]` entries rather than plain base addresses.
- Risks/study notes: this backend’s hardware packet is much less normalized than VDPU381’s, so field widths/order matter a lot; startup goes through `rkvdec->link` (`VDPU383_LINK_TIMEOUT_THRESHOLD`, `VDPU383_LINK_IP_ENABLE`, `VDPU383_LINK_DEC_ENABLE`) instead of a single legacy interrupt register.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-hevc.c`
- Purpose: VDPU383-specific HEVC backend that assembles one large SPS/PPS/POC/tile packet, validates controls, programs registers, and starts decode via the VDPU383 link block.
- Important symbols: `struct rkvdec_hevc_sps_pps` merges SPS, PPS, PPS extensions, MVC/POC, valid-bit, and tile information; helpers `set_column_row()`, `set_pps_ref_pic_poc()`, `rkvdec_hevc_validate_sps()`; ops are `rkvdec_vdpu383_hevc_fmt_ops`.
- Dependencies/integration: uses HEVC common tile/scaling/RPS helpers, `rkvdec-rcb.h`, and `rkvdec-vdpu383-regs.h`; chosen by `vdpu383_coded_fmts[]` in the core driver.
- Risks/study notes: unlike VDPU381, missing long/short-term SPS RPS controls are treated as fatal because the comment says VDPU383 can hit IOMMU page faults otherwise; reference programming and validity bits are explicitly limited to 15 DPB entries (`ARRAY_SIZE(...)-1`, `ref_is_valid:15`), so hardware capacity differs from generic 16-entry DPB views.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-regs.h`
- Purpose: register description for VDPU383’s common block, address blocks, codec-parameter block, and separate link control/status registers.
- Important symbols: offset macros `VDPU383_OFFSET_*`, timeout and link-control macros, `struct vdpu383_regs_common`, `struct vdpu383_regs_common_addr`, `struct vdpu383_regs_h26x_params`, `struct vdpu383_regs_h26x_addr`, and the top-level `struct vdpu383_regs_h26x`.
- Dependencies/integration: H.264 and HEVC VDPU383 backends fill these structs; the core IRQ handler also uses the link interrupt definitions here.
- Risks/study notes: the header guard macro is spelled `_RKVDEC_VDPU838_REGS_H_` even though the file is VDPU383; it is self-consistent in this file, but the typo is a good anchor when grepping. `reg140_162_rcb_info[11]` provides one more slot than the visible VDPU383 variant uses.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vp9.c`
- Purpose: VP9 backend for the older/common RKVDEC block, including probability-table packing, reference/segmentation state tracking across frames, hardware register programming, and post-decode probability adaptation.
- Important symbols: `struct rkvdec_vp9_priv_tbl` (probs + dual segmaps), `struct rkvdec_vp9_ctx` (probability tables, frame contexts, current/last frame metadata, count tables, regs), `rkvdec_vp9_run_preamble()`, `config_registers()`, `rkvdec_vp9_done()`, and exported ops `rkvdec_vp9_fmt_ops`.
- Dependencies/integration: consumes V4L2 VP9 frame and compressed-header controls plus lib helpers such as `v4l2_vp9_fw_update_probs()`, `v4l2_vp9_adapt_coef_probs()`, and `v4l2_vp9_adapt_noncoef_probs()`; uses the legacy register layout from `rkvdec-regs.h`.
- Risks/study notes: this file is stateful across frames, unlike the H.264/HEVC stateless backends, so `cur`/`last`, segmap flipping, and frame-context refresh rules are the core study path; probability/count packing is hardware-specific and brittle, and resolution must exactly match the already-selected decoded format or `validate_dec_params()` fails.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.c`
- Purpose: core Rockchip decoder driver covering format negotiation, V4L2 mem2mem plumbing, request/control setup, buffer lifecycle, runtime PM, watchdog/IRQ handling, SoC variant selection, and probe/remove.
- Important symbols/configuration: `rkvdec_*_ctrl_descs` and `*_coded_fmts[]` tables define per-codec controls/formats; `rkvdec_fill_decoded_pixfmt()` appends per-variant COLMV storage; `rkvdec_start_streaming()` allocates RCBs before backend `start()`; variant tables at the bottom bind SoC compatibles to ops, RCB size tables, and matrix-flattening rules.
- Dependencies/integration: backends plug in through `struct rkvdec_coded_fmt_ops`; V4L2 mem2mem, vb2 DMA-contig, runtime PM, IOMMU, genalloc SRAM pools, and clock APIs are all part of the core flow.
- Risks/study notes: multicore hardware is intentionally suppressed to one exposed instance (`rkvdec_disable_multicore()`), so scaling beyond one core is a known missing feature; IRQ/watchdog paths differ by variant and are a good place to study failure handling, especially IOMMU reset/restore behavior and the split between `regs` vs. `link` MMIO regions.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.h`
- Purpose: shared public/private driver header for Rockchip decoder core and backend modules.
- Important symbols: central object models (`struct rkvdec_dev`, `struct rkvdec_ctx`, `struct rkvdec_variant`, `struct rkvdec_coded_fmt_desc`, `struct rkvdec_coded_fmt_ops`, `struct rkvdec_aux_buf`), image-format enum `RKVDEC_IMG_FMT_*`, and helper declarations such as `rkvdec_run_preamble()` and `rkvdec_schedule_watchdog()`.
- Dependencies/integration: every backend includes this header; it provides the interface boundary between the core driver and codec-specific implementations.
- Risks/study notes: `ctx->priv` is backend-defined and untyped here, so backend/core coordination relies on strict call ordering; `colmv_offset` and decoded-buffer size expansion are central to all reference-capable codecs and worth tracking through `rkvdec_fill_decoded_pixfmt()`.

## `sources/bpf-next/drivers/media/platform/samsung/Kconfig`
- Purpose: top-level Samsung media-platform Kconfig aggregator.
- Important symbols/configuration: only `source` lines, one per Samsung media subdriver directory.
- Dependencies/integration: this file makes the Samsung subtrees visible to the kernel configuration system; it does not define symbols itself.
- Risks/study notes: ordering is purely inclusion order; any enablement behavior lives in the sourced child `Kconfig` files.

## `sources/bpf-next/drivers/media/platform/samsung/Makefile`
- Purpose: top-level Samsung media-platform build aggregator.
- Important symbols/configuration: `obj-y += .../` entries for each subdirectory.
- Dependencies/integration: ties Samsung media subtrees into the kernel build when their own Kconfig symbols enable objects below them.
- Risks/study notes: this file is declarative only; actual conditional build logic is inside child Makefiles.

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Kconfig`
- Purpose: Kconfig entry for the Exynos G-Scaler mem2mem driver.
- Important symbols/configuration: `config VIDEO_SAMSUNG_EXYNOS_GSC`, dependencies on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_EXYNOS || COMPILE_TEST`, plus `select VIDEOBUF2_DMA_CONTIG` and `select V4L2_MEM2MEM_DEV`.
- Dependencies/integration: controls whether `drivers/media/platform/samsung/exynos-gsc/` is built; ties the driver to the V4L2 mem2mem and DMA-contig infrastructure it uses in code.
- Risks/study notes: no hidden options here; architecture gating is broad enough for compile testing off-Exynos.

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Makefile`
- Purpose: object list for the Exynos G-Scaler driver.
- Important symbols/configuration: `exynos-gsc-objs := gsc-core.o gsc-m2m.o gsc-regs.o`, exported as `obj-$(CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC) += exynos-gsc.o`.
- Dependencies/integration: turns the driver into a single composite object when the Kconfig symbol is enabled.
- Risks/study notes: visible code here only shows `gsc-core.o`; mem2mem and register programming details are split into the other objects.

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.c`
- Purpose: main implementation for Samsung Exynos G-Scaler M2M driver: format tables, crop/scale validation, address preparation, control handling, IRQ/PM logic, SoC variant data, and probe/remove.
- Important symbols: `gsc_formats[]` enumerates supported pixel formats and plane layouts; helper families include format lookup (`find_fmt()`), scaling math (`gsc_cal_prescaler_ratio()`, `gsc_set_scaler_info()`), crop/selection validation, control setup (`gsc_ctrls_create()`), and address derivation (`gsc_prepare_addr()`); bottom-of-file tables describe per-SoC limits and clocks.
- Dependencies/integration: works with V4L2 mem2mem and vb2 DMA-contig, hardware helpers declared in `gsc-core.h`/`gsc-regs.h`, and device-tree match data via `exynos_gsc_match`; `gsc_register_m2m_device()`/`gsc_unregister_m2m_device()` are the external M2M integration points.
- Risks/study notes: many constraints are encoded as hard-coded format/variant tables, so capability changes require synchronized edits across tables and validation helpers; suspend/resume coordinates with in-flight M2M jobs through state bits and waitqueues, which is the key concurrency path to study.

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.h`
- Purpose: shared header for the Exynos G-Scaler driver, defining driver state, format/frame/scaler objects, variant metadata, and hardware/helper prototypes.
- Important symbols: core structs `gsc_fmt`, `gsc_frame`, `gsc_ctx`, `gsc_dev`, `gsc_variant`, `gsc_driverdata`; state/flag enums and macros (`ST_M2M_*`, `GSC_CTX_*`, `is_yuv420()`, `is_tiled()`); inline helpers for IRQ bits, state locking, and context/frame lookup.
- Dependencies/integration: included by `gsc-core.c` and the unseen companion source files; bridges policy code with low-level register helpers declared at the end of the file.
- Risks/study notes: the header mixes public driver model, inline MMIO helpers, and hardware API declarations, so it is the map for understanding how `gsc-core.c` delegates to `gsc-regs.o`/`gsc-m2m.o`; several fields in `gsc_ctx` are protected by the device spinlock, so study the lock helpers before changing state handling.
