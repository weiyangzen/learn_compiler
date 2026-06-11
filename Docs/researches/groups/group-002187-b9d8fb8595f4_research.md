## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.c`
- Purpose: low-level MediaTek JPEG decoder HW driver plus probe/IRQ/runtime-power glue for the decode engine.
- Important symbols: `mtk_jpeg_dec_fill_param()` derives output format, MCU/block geometry, DMA grouping, strides, and plane sizes from parsed JPEG sampling factors; `mtk_jpeg_dec_set_config()` programs all decode registers from `mtk_jpeg_dec_param`, bitstream, and framebuffer metadata; IRQ path uses `mtk_jpeg_dec_get_int_status()`, `mtk_jpeg_dec_enum_result()`, `mtk_jpeg_dec_reset()`, and `mtk_jpeg_dec_start()`.
- Dependencies: V4L2 mem2mem/vb2 APIs, platform/OF/PM runtime/clk APIs, register constants from `mtk_jpeg_dec_reg.h`, and core types from `mtk_jpeg_core.h`.
- Integration role: sits between JPEG header parsing and the higher-level mem2mem scheduler; the parsed `mtk_jpeg_dec_param` is consumed here to configure hardware and finalize payload sizes on completion.
- Risks: many helpers log alignment failures but still continue writing registers; IRQ handler warns on non-EOF but still marks buffers done; output ordering depends on `frame_num`/`last_done_frame_num` queue logic; timeout and IRQ paths both manually unwind clocks/PM state and must stay consistent.
- Study notes: color handling is driven by packed sampling signatures (`MTK_JPEG_COLOR_*`), grayscale is special-cased in DU membership, and 34-bit DMA support is handled by separate `_EXT` registers via `FIELD_PREP(MTK_JPEG_ADDR_MASK, upper_32_bits(...))`.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.h`
- Purpose: public decoder-HW interface and decode parameter/data structures shared by parser and runtime code.
- Important symbols: `struct mtk_jpeg_dec_param` carries parsed JPEG dimensions, sampling, quant table ids, computed strides, plane sizes, DMA grouping, and destination format; `struct mtk_jpeg_bs` and `struct mtk_jpeg_fb` describe input/output DMA buffers.
- Dependencies: includes vb2 core and register definitions from `mtk_jpeg_dec_reg.h`.
- Integration role: this is the ABI between parse stage (`mtk_jpeg_parse`) and hardware programming (`mtk_jpeg_dec_set_config`).
- Risks: result enum values are sparse (`ERROR_UNKNOWN = 6`), so callers must not assume dense numbering; header exposes many fields that must be initialized in the right order before `mtk_jpeg_dec_fill_param()`.
- Study notes: `MTK_JPEG_COMP_MAX` is fixed at 3, so this code path is limited to 1-component grayscale or 3-component JPEGs.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.c`
- Purpose: minimal JPEG header parser that extracts SOF0 image metadata and then asks decoder math code to derive hardware parameters.
- Important symbols: `mtk_jpeg_do_parse()` scans marker stream, only meaningfully interprets `JPEG_MARKER_SOF0`, and fills `pic_w`, `pic_h`, `comp_num`, `comp_id[]`, `sampling_*[]`, and `qtbl_num[]`; `mtk_jpeg_parse()` wraps parse + `mtk_jpeg_dec_fill_param()`.
- Dependencies: Linux JPEG marker constants from `<media/jpeg.h>` and decoder parameter logic from `mtk_jpeg_dec_hw.h`.
- Integration role: front-end validation/parsing step before the hardware block can be configured.
- Risks: supports baseline SOF0 only; segment skipping is byte-by-byte and permissive; parse failures are generic `false`; no deep validation of Huffman/quant tables or scan structure is done here.
- Study notes: the parser intentionally ignores most markers and treats restart/SOI/EOI/TEM as no-payload markers.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.h`
- Purpose: exports the JPEG parse entry point.
- Important symbols: `mtk_jpeg_parse(struct mtk_jpeg_dec_param *param, u8 *src_addr_va, u32 src_size)`.
- Dependencies: includes `mtk_jpeg_dec_hw.h` because the parser fills `struct mtk_jpeg_dec_param`.
- Integration role: thin boundary between raw bitstream memory and the derived decoder configuration.
- Risks: none in the header itself beyond tight coupling to decoder-HW data structures.
- Study notes: this module exposes a boolean success/failure interface only, not detailed parse error reporting.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_reg.h`
- Purpose: register offsets, interrupt bits, and core decoder hardware constants.
- Important symbols: IRQ masks (`BIT_INQST_MASK_*`), `MTK_JPEG_BLOCK_MAX`, `MTK_JPEG_DCTSIZE`, and all `JPGDEC_REG_*` offsets including 34-bit extension registers.
- Dependencies: consumed by decoder HW implementation.
- Integration role: hardware register map for all decoder register writes/reads.
- Risks: no field masks beyond interrupts; many callers hardcode masks locally, so register semantics are split across files.
- Study notes: presence of `_EXT` registers confirms >32-bit DMA address support on some variants.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.c`
- Purpose: low-level MediaTek JPEG encoder HW driver plus probe/IRQ/runtime-power handling.
- Important symbols: quality lookup table `mtk_jpeg_enc_quality[]`; core ops `mtk_jpeg_enc_reset()`, `mtk_jpeg_enc_start()`, `mtk_jpeg_enc_get_file_size()`, `mtk_jpeg_set_enc_src()`, `mtk_jpeg_set_enc_dst()`, and `mtk_jpeg_set_enc_params()`.
- Dependencies: vb2 DMA-contig APIs for source/destination addresses, V4L2 mem2mem APIs, platform/clk/PM runtime, and types from `mtk_jpeg_core.h`.
- Integration role: encoder counterpart to decoder HW code, translating V4L2 context state into register programming and final encoded byte count.
- Risks: 34-bit destination end-address programming uses `addr_ext + size`, which assumes extension semantics compatible with simple arithmetic; IRQ path treats any non-DONE interrupt as warning but still completes buffers; timeout and IRQ unwind logic mirror each other and must remain aligned.
- Study notes: supported input formats are effectively driven by `ctx->out_q.fmt->fourcc` and `hw_format`; quality setting is quantized to a small hardware-supported table rather than arbitrary user values.

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.h`
- Purpose: encoder register bits/constants, quality codes, and exported HW entry points.
- Important symbols: interrupt/CTRL bits, hardware quality enumerations, register offsets (`JPEG_ENC_*`), and `struct mtk_jpeg_enc_qlt`.
- Dependencies: `mtk_jpeg_core.h` for context definitions.
- Integration role: shared contract between encoder runtime code and low-level register programming.
- Risks: typo `JEPG_ENC_YUV_FORMAT_NV21` is visible in a define; harmless if used consistently, but easy to propagate.
- Study notes: output byte count is derived from DMA pointer registers rather than a dedicated size register.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/Kconfig`
- Purpose: Kconfig entry for legacy MediaTek MDP mem2mem driver.
- Important configuration: `CONFIG_VIDEO_MEDIATEK_MDP` depends on V4L2 mem2mem/media/platform prerequisites and selects DMA-contig, mem2mem core, and MediaTek VPU support.
- Dependencies: `MTK_IOMMU`, `MTK_SMI`, `VIDEO_DEV`, `ARCH_MEDIATEK`, `VIDEO_MEDIATEK_VPU`.
- Integration role: build-time gate for `mtk-mdp` module.
- Risks: hard select of VPU support reflects firmware dependency; the help text is MT8173-specific.
- Study notes: this is the older VPU-backed MDP generation, distinct from `mdp3`.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/Makefile`
- Purpose: build recipe for the legacy `mtk-mdp` driver.
- Important configuration: aggregates `mtk_mdp_core.o`, `mtk_mdp_comp.o`, `mtk_mdp_m2m.o`, `mtk_mdp_regs.o`, `mtk_mdp_vpu.o`; adds VPU include path with `ccflags-y`.
- Dependencies: VPU headers under `drivers/media/platform/mediatek/vpu`.
- Integration role: ties the legacy MDP stack into a single module.
- Risks: compile depends on external header layout via extra include path.
- Study notes: no per-SoC source split here; SoC specialization is small and largely embedded in code.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.c`
- Purpose: component-level init/deinit and simple clock gating helpers for legacy MDP function blocks.
- Important symbols: `mtk_mdp_comp_init()` grabs DT node reference and per-node clocks; `mtk_mdp_comp_clock_on/off()` enable/disable up to two clocks; RDMA is the only component allowed two clocks.
- Dependencies: OF clock APIs and `mtk_mdp_comp.h`.
- Integration role: used by core probe to discover sibling hardware blocks and manage their clocks during PM transitions.
- Risks: on clock acquisition failure, previously acquired clocks are not explicitly released here; deinit only drops node reference.
- Study notes: the “component” abstraction is lightweight: just DT node, clock array, and type.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.h`
- Purpose: legacy MDP component type enum and state container.
- Important symbols: `enum mtk_mdp_comp_type` with RDMA/RSZ/WDMA/WROT, `struct mtk_mdp_comp` with `list_head`, `device_node`, `clk[2]`, and type.
- Dependencies: Linux list/device-tree/clk types via indirect includes.
- Integration role: shared representation for per-block discovery and clock control.
- Risks: fixed `clk[2]` encodes assumptions about component clock topology.
- Study notes: comments label `MTK_MDP_RSZ` as “Riszer”, showing the file’s age.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.c`
- Purpose: top-level legacy MDP platform driver, component discovery, V4L2/VPU bring-up, watchdog/error handling, and PM callbacks.
- Important symbols: DT match tables for MT8173 and child components; `mtk_mdp_probe()` discovers sibling blocks, allocates workqueues, registers V4L2 and mem2mem devices, binds VPU reset handler, and enables runtime PM.
- Dependencies: `mtk_mdp_comp.*`, `mtk_mdp_m2m.*`, `mtk_vpu.h`, workqueues, V4L2 core, PM runtime.
- Integration role: owns global `struct mtk_mdp_dev`, component list, context list, workqueues, and system/runtime suspend behavior.
- Risks: probe path mixes child-node and sibling-node DT layouts; error unwinding is manual; watchdog reset marks all contexts `MTK_MDP_CTX_ERROR` without buffer-specific recovery.
- Study notes: VPU watchdog callback is indirect: reset handler only queues `wdt_work`, and contexts are failed lazily from that worker.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.h`
- Purpose: core data model for the legacy MDP driver.
- Important symbols: format/frame/context/device structs, variant scaling/alignment limits, flags like `MTK_MDP_VPU_INIT` and `MTK_MDP_CTX_ERROR`, and debug macros gated by `DEBUG`.
- Dependencies: V4L2/vb2 APIs plus `mtk_mdp_vpu.h` and `mtk_mdp_comp.h`.
- Integration role: common type layer shared across m2m, VPU, register-population, and core files.
- Risks: `mtk_mdp_pix_limit` is referenced through pointers here but its concrete definition lives in `mtk_mdp_m2m.c`, so consumers rely on forward visibility elsewhere.
- Study notes: the driver keeps image metadata in `mtk_mdp_frame` and mirrors V4L2 colorspace fields in the context.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_ipi.h`
- Purpose: packed AP<->VPU message and shared-memory layout for legacy MDP offload.
- Important symbols: message ids (`AP_MDP_*`, `VPU_MDP_*`), IPI structs for init/process/deinit, `struct mdp_process_vsi` containing src/dst config, buffers, and misc transform fields.
- Dependencies: fixed-width integer types and `#pragma pack(push, 4)` ABI constraints.
- Integration role: firmware ABI consumed by `mtk_mdp_vpu.c` and register-population code.
- Risks: ABI is hard-coded and versionless in this file; field-size/layout drift would break firmware communication.
- Study notes: source/destination config carries crop and stride info, while actual plane addresses live in `mdp_buffer`.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.c`
- Purpose: V4L2 mem2mem frontend for the legacy MDP driver, including formats, buffer queues, selection/crop/scale validation, controls, context lifecycle, and worker scheduling.
- Important symbols: format table `mtk_mdp_formats[]`; `mtk_mdp_try_fmt_mplane()` and `mtk_mdp_try_crop()` for bounds/alignment enforcement; worker `mtk_mdp_m2m_worker()` translates current buffers into VPU/shared-memory state and calls `mtk_mdp_vpu_process()`.
- Dependencies: V4L2 mem2mem/ioctl/control APIs, vb2 DMA-contig, PM runtime, register-population helpers from `mtk_mdp_regs.h`, and VPU helpers.
- Integration role: user-facing `/dev/video*` interface for format negotiation, crop/compose, controls, buffer management, and job dispatch.
- Risks: default payload initialization is simplistic; release path deinitializes per-context VPU state but does not visibly unregister global VPU support when last context closes; scaling ratio checks use integer division and may under-detect borderline ratios.
- Study notes: single-plane `V4L2_PIX_FMT_YVU420` is expanded into derived U/V addresses manually in `mtk_mdp_prepare_addr()`, which is an important format-specific quirk.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.h`
- Purpose: small public header for legacy MDP mem2mem registration and state helpers.
- Important symbols: `mtk_mdp_ctx_state_lock_set()`, `mtk_mdp_register_m2m_device()`, `mtk_mdp_unregister_m2m_device()`.
- Dependencies: `struct mtk_mdp_ctx`/`struct mtk_mdp_dev` from core header through includers.
- Integration role: lets core and watchdog code interact with the mem2mem layer without exposing the whole implementation.
- Risks: very thin API; most semantics stay implicit in `mtk_mdp_m2m.c`.
- Study notes: only the state-setter is exported, not a state-clearer/checker.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.c`
- Purpose: fills legacy VPU shared-memory structures from current V4L2 frame/context state.
- Important symbols: `mtk_mdp_map_color_format()` converts V4L2 fourcc to firmware-facing MDP color enums; `mtk_mdp_hw_set_*` functions populate `ctx->vpu.vsi`.
- Dependencies: shared-memory structs from `mtk_mdp_ipi.h` via core/VPU headers.
- Integration role: bridge between Linux/V4L2 state and firmware ABI, not direct MMIO programming.
- Risks: unknown formats only log and return `MDP_COLOR_UNKNOWN`; stride fields are deliberately zeroed because “MDP will calculate it by color format,” so firmware assumptions are critical.
- Study notes: despite filename `regs`, this file is about VPU message content, not register writes.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.h`
- Purpose: prototypes for the legacy VPU-shared-structure population helpers.
- Important symbols: `mtk_mdp_hw_set_input_addr()`, `mtk_mdp_hw_set_output_addr()`, size/format/rotation/alpha setters.
- Dependencies: core types.
- Integration role: internal contract used by the mem2mem worker.
- Risks: none beyond the implicit coupling with firmware struct layout.
- Study notes: naming stays “hw_set” even though the destination is VPU shared memory.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.c`
- Purpose: VPU communication layer for the legacy MDP driver.
- Important symbols: `mtk_mdp_vpu_ipi_handler()` handles init/process/deinit acknowledgements; `mtk_mdp_vpu_init()`, `mtk_mdp_vpu_deinit()`, and `mtk_mdp_vpu_process()` send packed IPI messages; `mtk_mdp_vpu_handle_init_ack()` maps VPU shared memory into kernel VA.
- Dependencies: VPU platform APIs (`vpu_ipi_register`, `vpu_ipi_send`, `vpu_mapping_dm_addr`) and ABI structs from `mtk_mdp_ipi.h`.
- Integration role: performs the actual RPC between Linux driver and offloaded MDP firmware.
- Risks: synchronous send path only checks `vpu->failure` after send; unknown msg ids are only logged; ABI assumes `ap_inst` round-trips safely through firmware.
- Study notes: `vpulock` serializes all VPU sends at the device level.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.h`
- Purpose: declares the per-context VPU instance state and RPC entry points.
- Important symbols: `struct mtk_mdp_vpu` stores platform device, firmware instance address, failure status, and mapped `mdp_process_vsi *`.
- Dependencies: `mtk_mdp_ipi.h` for the shared structure type.
- Integration role: embedded in `struct mtk_mdp_ctx` as the firmware-offload handle.
- Risks: no lifetime annotations; caller must ensure `vsi` is valid after init ack only.
- Study notes: `failure` is an out-of-band status latch updated by the IPI handler.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/Kconfig`
- Purpose: Kconfig for the newer `mdp3` driver generation.
- Important configuration: `CONFIG_VIDEO_MEDIATEK_MDP3` depends on DMA, remoteproc/SCP, MMSYS, CMDQ, and selects vb2 DMA-contig plus V4L2 mem2mem.
- Dependencies: SCP/CMDQ/MMSYS ecosystem rather than legacy VPU selection.
- Integration role: build-time gate for the newer pipeline-programmed MDP stack.
- Risks: default `n`; substantial firmware/control-plane dependencies are implied by the dependency set.
- Study notes: help text identifies MT8183 origin, but visible code already carries MT8188/MT8195 data.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/Makefile`
- Purpose: build recipe for `mtk-mdp3`.
- Important configuration: links cfg/core/vpu/regs/m2m/comp/cmdq objects into one module.
- Dependencies: no extra include path hacks are visible here.
- Integration role: packages the newer command-queue-driven stack.
- Risks: object split suggests tight cross-file coupling; missing any one source would break the module.
- Study notes: compared with legacy MDP, `cmdq` and richer platform cfg are first-class pieces.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_cfg_data.c`
- Purpose: SoC configuration database for MDP3: component ids, infra device matches, mutex routing, per-component metadata, supported formats, limits, pipe mapping, and exported driver-data objects.
- Important symbols: `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, `mt8195_mdp_driver_data`; component tables `*_mdp_comp_data[]`; format tables `mt8183_formats[]` and `mt8195_formats[]`; helper lookups `mdp_cfg_get_id_inner()`, `mdp_cfg_get_id_public()`, `mdp_cfg_comp_is_dummy()`.
- Dependencies: `mtk-img-ipi.h`, `mtk-mdp3-cfg.h`, `mtk-mdp3-core.h`, `mtk-mdp3-comp.h`, `mtk-mdp3-regs.h`.
- Integration role: central declarative source used by probe, component discovery, format negotiation, mutex programming, and pipeline construction.
- Risks: MT8188 uses `MT8195`-named config in several places and `#define MT8188 8195` appears elsewhere, so platform discrimination is intentionally collapsed in some paths; table correctness is critical and hard to validate locally.
- Study notes: component data entries bundle match info, clock/reg metadata, and optional blend-helper metadata, which later drives companion-clock and mutex behavior.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_aal.h`
- Purpose: AAL register offset and mask definitions for MDP3.
- Important symbols: `MDP_AAL_EN`, `MDP_AAL_CFG`, size/output registers, and matching `*_MASK` constants.
- Dependencies: consumed by component programming code.
- Integration role: isolates AAL MMIO layout from command-queue logic.
- Risks: masks are raw literals; no field breakdown is provided here.
- Study notes: `CFG_MAIN` exists separately from `CFG`, which matches the two-stage programming seen in `mtk-mdp3-comp.c`.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ccorr.h`
- Purpose: CCORR register map and masks.
- Important symbols: `MDP_CCORR_EN`, `MDP_CCORR_CFG`, `MDP_CCORR_SIZE`.
- Dependencies: component config code.
- Integration role: used for relay-mode enable and size programming.
- Risks: minimal map; behavior relies on caller knowing which bits matter.
- Study notes: size mask is symmetric 13-bit width/height packing.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_color.h`
- Purpose: COLOR block register offsets and masks.
- Important symbols: start/interrupt/output-select/internal-size registers and CM enable bits.
- Dependencies: component config code.
- Integration role: supports initialization, per-frame start programming, and per-subframe size updates.
- Risks: many masks are broad and opaque.
- Study notes: the driver uses this block mostly in a relay/configuration role, not for rich color-matrix programming.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_fg.h`
- Purpose: FG block register map.
- Important symbols: `MDP_FG_TRIGGER`, `MDP_FG_FG_CTRL_0`, `MDP_FG_FG_CK_EN`, tile info registers.
- Dependencies: component config code.
- Integration role: supports reset/trigger and per-subframe tile programming.
- Risks: no field semantics beyond masks.
- Study notes: the visible component code uses FG only on MT8195-style layouts.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_hdr.h`
- Purpose: HDR block register definitions.
- Important symbols: top/relay/size/histogram/tile-position registers and masks.
- Dependencies: component config code.
- Integration role: lets command-queue programming control HDR enable, relay, histogram, and subframe geometry.
- Risks: histogram address/control fields are mask-heavy and easy to misuse without external docs.
- Study notes: HDR subframe programming mixes geometry and histogram enable/address state.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_merge.h`
- Purpose: MERGE block register definitions.
- Important symbols: enable and several config registers `CFG_0/4/12/24/25`.
- Dependencies: component and resize merge-path logic.
- Integration role: auxiliary block for RSZ2/RSZ3 pipelines on newer SoCs.
- Risks: all masks are `0xFFFFFFFF`, so callers must know exact bit encoding elsewhere.
- Study notes: merge is configured as a companion to certain resizer paths, not as a standalone processing element here.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_ovl.h`
- Purpose: OVL register map and masks.
- Important symbols: enable, ROI, datapath/source control, layer 0 config, and layer 0 source size.
- Dependencies: component config code.
- Integration role: used for simple relay-style overlay path configuration.
- Risks: relay vs active composition semantics are encoded in magic bits in callers.
- Study notes: only layer 0 is touched in visible code.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_pad.h`
- Purpose: PAD register map and masks.
- Important symbols: `MDP_PAD_CON`, picture size, width/height size registers.
- Dependencies: component config code.
- Integration role: padding block programming for newer pipelines.
- Risks: extremely minimal abstraction; meaning of width/height size vs pic size is external.
- Study notes: visible code resets width/height then writes `PIC_SIZE` per subframe.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rdma.h`
- Purpose: RDMA register map and masks for MDP3, including source base/end/offset, geometry, transform, and DMABUF/ultra-threshold registers.
- Important symbols: `MDP_RDMA_*` offsets, especially `SRC_BASE_*`, `SRC_END_*`, `SRC_OFFSET_*`, `MF_*`, `TRANSFORM_0`, and DMABUF threshold registers.
- Dependencies: RDMA component ops and SoC capability flags.
- Integration role: one of the main DMA ingress engines in the pipeline.
- Risks: large surface with many SoC-conditional fields; some masks differ subtly from what callers use.
- Study notes: UFO/10-bit support is visible via dedicated decode-length base registers.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_rsz.h`
- Purpose: RSZ register definitions for scaler programming.
- Important symbols: enable/control/input-output size/coeff-step/subpixel offset registers and `RSZ_ETC_CONTROL`.
- Dependencies: resize component ops.
- Integration role: core scaling block in many MDP pipelines.
- Risks: many control masks are dense and undocumented here.
- Study notes: the visible driver programs separate luma/chroma offsets and can toggle extra ETC control on newer SoCs.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_tdshp.h`
- Purpose: TDSHP register map for sharpening/histogram-related control.
- Important symbols: histogram config, TDSHP control/cfg/input/output geometry, histogram init addresses.
- Dependencies: TDSHP component ops and platform config flags.
- Integration role: optional sharpening/post-processing stage.
- Risks: histogram region size depends on platform-config fields such as `tdshp_hist_num`.
- Study notes: the component code explicitly zeroes histogram RAM during init.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wdma.h`
- Purpose: WDMA register offsets and masks.
- Important symbols: enable/reset/config, size/clip, destination pitch/address/offset, and debug flow control.
- Dependencies: WDMA component ops.
- Integration role: DMA egress block for writeback pipelines.
- Risks: visible code only programs this on MT8183-style layouts.
- Study notes: alpha and UV pitch are first-class registers, matching planar output handling.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_reg_wrot.h`
- Purpose: WROT register map and masks for rotated writeback.
- Important symbols: control/reset/crop/target size/offset/stride/base address/pre-ultra/scan-10bit/pending-zero registers.
- Dependencies: WROT component ops and platform feature flags.
- Integration role: main rotated output DMA block in many MDP3 pipelines.
- Risks: 10-bit, filter, and DMA-DCM behavior is highly SoC-dependent and controlled by scattered magic bits.
- Study notes: separate Y/C/V offsets and strides make this block the richest writeback endpoint in the visible code.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8183.h`
- Purpose: packed shared-memory schema for MT8183-side ISP/MDP subframe config emitted toward SCP/VPU.
- Important symbols: `IMG_MAX_SUBFRAMES_8183`, per-component structs like `mdp_rdma_data_8183`, `mdp_rsz_data_8183`, `mdp_wrot_data_8183`, `mdp_wdma_data_8183`, and top-level `img_config_8183`.
- Dependencies: `mtk-mdp3-type.h` and `__packed` ABI assumptions.
- Integration role: platform-specific config payload layout used by higher-level generic `img_config` union.
- Risks: hard ABI lock with SCP firmware, hinted by the MD5 comment; all field widths are fixed and compact.
- Study notes: 8183 uses many `u16`/bitfield-packed frame fields, unlike the wider 8195 layout.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8195.h`
- Purpose: packed shared-memory schema for MT8195/MT8188-class pipelines.
- Important symbols: `IMG_MAX_SUBFRAMES_8195`, richer per-block structs for RDMA/FG/HDR/AAL/RSZ/TDSHP/COLOR/OVL/PAD/TCC/WROT/WDMA, and `img_config_8195`.
- Dependencies: `mtk-mdp3-type.h`.
- Integration role: newer, wider ABI used by `img_config`/`img_compparam` unions and SoC config logic.
- Risks: ABI drift would be severe; struct breadth makes partial initialization bugs likely if generator code misses fields.
- Study notes: 8195 schema expands many 8183 `u16` fields to `u32` and adds more tuning/performance knobs.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-img-ipi.h`
- Purpose: generic image-processing IPI/frameparam ABI and platform-discriminated config access macros for MDP3.
- Important symbols: top-level frame message structs (`img_ipi_frameparam`, `img_ipi_param`), buffer/format structs, control flags, platform ids, and the `CFG_*` macros that abstract `8183` vs `8195` union layout access.
- Dependencies: includes both shared-memory schema headers and `mtk-mdp3-type.h`.
- Integration role: common ABI layer used by config generation, command queue code, and component programming.
- Risks: `#define MT8188 8195` intentionally aliases MT8188 to the 8195 layout, which is subtle and important; all access macros depend on correct platform id and non-error pointers.
- Study notes: the macros are central to the whole codebase; almost every platform-conditional access flows through `CFG_GET`, `CFG_ADDR`, or `CFG_COMP`.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cfg.h`
- Purpose: public declarations for the MDP3 SoC config database.
- Important symbols: exported `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, `mt8195_mdp_driver_data`, plus component-id conversion helpers.
- Dependencies: Linux types and forward declarations of `mdp_dev` and `enum mtk_mdp_comp_id`.
- Integration role: lets the rest of MDP3 consume the declarative platform database without including its implementation.
- Risks: helper semantics depend entirely on the correctness of `mdp_cfg_data.c` tables.
- Study notes: this is the main external face of the large cfg-data file.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.c`
- Purpose: command-queue assembly and submission engine for MDP3 pipelines.
- Important symbols: `struct mdp_path` tracks resolved component contexts plus config/compose state; `mdp_cmdq_prepare()` builds a `cmdq_pkt`; `mdp_path_config()` and `mdp_path_config_subfrm()` walk per-frame and per-subframe component ops; `mdp_cmdq_send()` prepares one or two parallel pipelines and submits them through mailbox/CMDQ.
- Dependencies: CMDQ/mailbox APIs, mutex APIs, MDP3 config/component/core/m2m headers, and `mtk-img-ipi.h`.
- Integration role: converts firmware-generated `img_config` + runtime frame params into executable CMDQ packets, handles clock/mutex prep, and cleans up asynchronously from CMDQ callbacks.
- Risks: heavy platform-conditional union access; output-disable logic reads `frame.output_disable` twice for both output/tile decisions; callback cleanup is complex and duplicated between normal and queue-work failure paths; correctness depends on `cmd->comps[0]` identifying pipeline mutex choice.
- Study notes: dual-pipeline jobs are selected by stream type via `__get_pp_num()`, and the code uses `cmdq_pkt_jump_rel(..., mdp->cmdq_shift_pa[pp_idx])` to chain/loop packet execution.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.h`
- Purpose: public types and entry point for MDP3 CMDQ submission.
- Important symbols: `struct mdp_cmdq_param` bundles config, frame params, optional compose rectangles, callback, and context; `struct mdp_cmdq_cmd` is the prepared async command object; `mdp_cmdq_send()` submits work.
- Dependencies: CMDQ types and `mtk-img-ipi.h`.
- Integration role: interface between mem2mem/job code and the command-packet builder.
- Risks: callback data ownership/lifetime is implicit; `user_cb_data` exists in the struct but visible callback path forwards only `cmdq_cb_data`.
- Study notes: `pp_idx` tracks which post-processing pipe a command instance belongs to.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.c`
- Purpose: MDP3 component discovery, clock/PM management, per-component command-queue ops, and context binding from generic config records to concrete hardware blocks.
- Important symbols: large `mdp_comp_ops` implementations for RDMA/RSZ/WROT/WDMA/TDSHP/COLOR/CCORR/AAL/HDR/FG/OVL/PAD; discovery helpers `mdp_comp_config()`, `mdp_comp_create()`, `mdp_comp_ctx_config()`; clock helpers `mdp_comp_clock_on/off()` and batched variants.
- Dependencies: SoC config tables, core/regs headers, MMIO register headers, PM runtime, OF/CMDQ register lookup, and many `MM_REG_*` macros from elsewhere.
- Integration role: this is the hardware-programming heart of MDP3; CMDQ code delegates almost all per-block frame/subframe programming to these ops.
- Risks: pervasive platform branches via global `p_id`; some blocks are only meaningfully implemented for one layout family; companion blend/merge/clock logic is table-driven and easy to misconfigure; many magic masks/bits are embedded directly in the ops.
- Study notes: `mdp_comp_ctx_config()` is the key binder from generic `img_compparam` entries to live `mdp_comp` objects plus input/output frame references, and `get_comp_flag()` exposes shared-resource semantics such as RDMA0/RSZ1 SRAM sharing.
