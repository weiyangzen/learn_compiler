## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-core.c`
- Purpose: V4L2 subdevice for the C3 ISP core. It owns the main sink/source pads, negotiates media-bus formats, programs core frame/phase registers, emits `V4L2_EVENT_FRAME_SYNC`, and coordinates upstream streaming.
- Important symbols/config: `c3_isp_core_fmts[]` is the authoritative pad/code table, including Bayer phase offsets and raw-vs-YUV classification. `c3_isp_core_cfg_format()` writes frame/input/stat-region sizes and applies phase offsets to BLC/WB/LNS, 3A, and demosaic blocks. `c3_isp_core_enable_streams()` only starts hardware when enabled output links match `isp->pipe.start_count`.
- Dependencies/integration: Relies on register helpers from `c3-isp-dev.c`, register macros from `c3-isp-regs.h`, and pad IDs/types from `c3-isp-common.h`. It sits between the MIPI-side producer and three resizer outputs plus params/stats metadata pads.
- Risks/study notes: `c3_isp_core_cfg_format()` dereferences `isp_fmt` without a null check, so correctness depends on prior format validation. `c3_isp_core_streams_ready()` compares `link->flags == MEDIA_LNK_FL_ENABLED`, which is stricter than testing the enabled bit and could miscount links if other flags are set. Output-source format/colorimetry follows sink width/height, but metadata pads are pass-through only.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-dev.c`
- Purpose: Top-level platform driver for the C3 ISP pipeline. It manages MMIO/IRQ/PM/clocks, registers the media and V4L2 devices, wires subdevices/video nodes together, and handles frame interrupts.
- Important symbols/config: `c3_isp_read()`, `c3_isp_write()`, and `c3_isp_update_bits()` are the shared register access layer. `c3_isp_irq_handler()` clears `ISP_TOP_RO_IRQ_STAT`, runs stats/params/capture ISR hooks on frame end, increments `frm_sequence`, and queues SOF on frame reset. `isp_info` declares two clocks: `"vapb"` and `"isp0"`.
- Dependencies/integration: Calls `c3_isp_core_register()`, `c3_isp_resizers_register()`, `c3_isp_stats_register()`, `c3_isp_params_register()`, and capture registration from other translation units. Uses async notifier/fwnode graph to link the upstream sensor-facing subdevice into the ISP core sink.
- Risks/study notes: The probe order matters: media/V4L2 device first, then subdevices, then async notifier, then IRQ, then video nodes and links. Failure unwinding is explicit and worth tracing if debugging partial initialization. No explicit runtime-PM get/put is done here during IRQ-driven work; child stream enable paths appear responsible for powering the block.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-params.c`
- Purpose: Metadata-output video node that accepts ISP parameter buffers from userspace, validates block layout, copies them into internal scratch storage, and programs ISP modules at frame boundaries.
- Important symbols/config: `union c3_isp_params_block` overlays all supported parameter block payloads. `c3_isp_params_handlers[]` maps block type to hardware writer for AWB gains/config, AE/AF config, post-gamma LUT, CCM, CSC, and BLC. `c3_isp_params_pre_cfg()` disables many unused ISP blocks and seeds hardware from the first queued params buffer before streaming.
- Dependencies/integration: Uses `v4l2_isp_params_validate_buffer*()` helpers and block-layout types from `linux/media/amlogic/c3-isp-config.h`. Shares IRQ/frame sequencing with `c3_isp_stats_isr()` and is triggered from `c3_isp_irq_handler()` on frame end. Buffers use `vb2_vmalloc_memops` and an internal `kvmalloc` scratch copy per queued buffer.
- Risks/study notes: `c3_isp_params_cfg_blocks()` trusts validated block sequencing and walks by `block->header.size`; malformed data would be dangerous without validator coverage. The ISR holds `buff_lock` while programming many registers, so long register sequences may increase interrupt latency. `ISP_LSWB_WB_GAIN2_IR_GAIN` is loaded from `gb_gain`, which may be intentional reuse or a hardware quirk worth verifying against docs.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-regs.h`
- Purpose: Central register/bitfield map for the C3 ISP core, resizer/scaler, 3A statistics, writeback, color-matrix, and related display-path blocks.
- Important symbols/config: Defines top-level path/IRQ control (`ISP_TOP_*`), image-processing enables (`ISP_TOP_FEO/FED/BEO/BED_*`), 3A control/geometry (`ISP_AF_*`, `ISP_AE_*`, `ISP_AWB_*`), LUT/matrix programming (`ISP_PST_GAMMA_*`, `ISP_CCM_*`, `ISP_CM0_*`), resizer/display path registers (`DISP0_*`, `ISP_SCALE0_*`), and stats DMA write registers (`VIU_DMAWR_*`).
- Dependencies/integration: Consumed throughout the C3 ISP driver family. Macros encode ABI-like hardware contracts, especially field widths, base-address shifts, and “size minus one” end-coordinate conventions.
- Risks/study notes: Many macros assume callers pass already-ranged values; there is no automatic masking before shifting. Several address macros encode hardware alignment, e.g. DMA base address fields shift by 4, writeback base by 4, some end coordinates store `x - 1`. Any bug here propagates silently across multiple driver units.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-resizer.c`
- Purpose: Three V4L2 resizer subdevices downstream of the ISP core. They negotiate crop/compose/source formats, program crop/scale hardware, and forward stream enable/disable to the core.
- Important symbols/config: `c3_isp_rsz_fmts[]` allows raw 16-bit Bayer and `YUV10_1X30`. `c3_isp_rsz_pps_enable()` is the main scaler algorithm, deciding normal vs pre-scaling, tap count, 4:4:4-to-4:2:2 conversion, and phase-step programming. `c3_isp_rsz_start()` selects raw direct-from-MIPI vs core output path based on sink format and enables the corresponding `DISP` path.
- Dependencies/integration: Uses `c3-isp-regs.h` heavily for crop/PPS/programming and depends on core source pads `C3_ISP_CORE_PAD_SOURCE_VIDEO_{0,1,2}`. `c3_isp_rsz_enable_streams()` also primes params/stats blocks before asking the core to stream.
- Risks/study notes: `c3_isp_rsz_set_source_fmt()` assumes `rsz_find_format_by_code()` succeeds for the inherited sink code and dereferences without a null check. Selection logic aligns crop/compose sizes to even values, which can silently change user requests. Raw inputs skip PPS entirely and switch display input selection to MIPI output, so the resizer doubles as both scaler and raw-routing block.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-stats.c`
- Purpose: Metadata-capture video node for AF/AWB/AE statistics. It prepares DMA destinations, exposes a V4L2 meta capture queue, and completes buffers from the frame-end ISR.
- Important symbols/config: `c3_isp_stats_pre_cfg()` configures AF stat source selection, AE luma mode, and DMA sizes in 16-byte units. `c3_isp_stats_cfg_dmawr_addr()` lays out AWB, AE, and AF stats structures sequentially inside one userspace buffer. `c3_isp_stats_isr()` completes the current buffer and rotates to the next pending one.
- Dependencies/integration: Requires contiguous DMA buffers via `vb2_dma_contig_memops`; the hardware writes directly into userspace-backed capture memory. Integrates with `c3_isp_irq_handler()` and uses struct sizes from `linux/media/amlogic/c3-isp-config.h`.
- Risks/study notes: Buffer layout is fixed by struct sizes, so any ABI mismatch in userspace/kernel headers would corrupt interpretation. `min_queued_buffers = 2` suggests one active DMA target plus one queued replacement; starvation will leave `stats->buff` null and stats DMA unprepared. Unlike params, no content validation exists because hardware is producing the payload.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/Kconfig`
- Purpose: Build-time option for the C3 MIPI adapter bridge driver.
- Important symbols/config: `CONFIG_VIDEO_C3_MIPI_ADAPTER` is tristate, depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`, and selects `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`.
- Dependencies/integration: This is the Kconfig hook that makes the adapter subdevice available to the media graph between CSI-2 receiver and ISP.
- Risks/study notes: No extra dependency on CSI-2 support is enforced here; graph completeness is left to DT/media topology.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/Makefile`
- Purpose: Kernel build glue for the C3 MIPI adapter.
- Important symbols/config: Builds `c3-mipi-adap.o` when `CONFIG_VIDEO_C3_MIPI_ADAPTER` is enabled.
- Dependencies/integration: Minimal single-object module composition; all logic lives in one C file.
- Risks/study notes: None beyond standard Kbuild wiring.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-adapter/c3-mipi-adap.c`
- Purpose: V4L2 bridge subdevice for the C3 MIPI adapter block that reformats direct CSI input into the ISP-facing raw stream.
- Important symbols/config: Register addresses are encoded with submodule tags via `ADAP_REG_T/F/R()` and decoded by `c3_mipi_adap_update_bits()`. `c3_mipi_adap_cfg_top()`, `_cfg_frontend()`, `_cfg_rd0()`, `_cfg_pixel0()`, and `_cfg_alig()` program the full direct-mode data path. Supported formats are only RAW10/RAW12 Bayer variants via `c3_mipi_adap_formats[]`.
- Dependencies/integration: Asynchronous notifier links an upstream source to the adapter sink pad; on stream enable it runtime-resumes clocks, configures hardware from sink format, and then enables upstream streaming. Intended downstream consumer is the ISP core sink.
- Risks/study notes: `c3_mipi_adap_enable_streams()` ignores the return value of `pm_runtime_resume_and_get()`. `c3_mipi_adap_cfg_pixel0()` assumes `fmt->code` is supported and dereferences `pix` without a null check, relying on prior format negotiation. Hardcoded VS/HS VC selection and RAW packet enable mean no support for non-VC0 or YUV payloads in this implementation.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/Kconfig`
- Purpose: Build-time option for the C3 MIPI CSI-2 receiver driver.
- Important symbols/config: `CONFIG_VIDEO_C3_MIPI_CSI2` is tristate with the same Meson/OF/V4L2 subdevice dependencies and selects as the adapter driver.
- Dependencies/integration: Enables the CSI-2 receiver subdevice at the sensor-facing edge of the media graph.
- Risks/study notes: As with the adapter Kconfig, topology compatibility is not expressed here and must come from DT and runtime graph binding.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/Makefile`
- Purpose: Kernel build glue for the C3 MIPI CSI-2 receiver.
- Important symbols/config: Builds `c3-mipi-csi2.o` when `CONFIG_VIDEO_C3_MIPI_CSI2` is enabled.
- Dependencies/integration: Single-object module.
- Risks/study notes: None beyond standard Kbuild wiring.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/mipi-csi2/c3-mipi-csi2.c`
- Purpose: V4L2 bridge subdevice for the C3 CSI-2 receiver. It configures the analog PHY, digital PHY, and host controller based on the attached sensor bus and negotiated link frequency.
- Important symbols/config: Submodule-tagged register encoding via `CSI2_REG_A/D/H()`. `c3_mipi_csi_cfg_dphy()` computes `THS_SETTLE` from lane rate and programs many timing constants. `c3_mipi_csi_start_stream()` derives `lane_rate = 2 * link_freq` using `v4l2_get_link_freq()` and rejects rates above `1.5 GHz`. `c3_mipi_csi_async_register()` parses the local CSI-2 endpoint into `csi->bus`.
- Dependencies/integration: Uses the async notifier to bind an upstream sensor on the sink pad; on stream enable it powers clocks, configures PHY/host, then forwards streaming upstream. Downstream it presents a source pad for the MIPI adapter.
- Risks/study notes: `c3_mipi_csi_enable_streams()` also ignores the return from `pm_runtime_resume_and_get()` and ignores the return from `c3_mipi_csi_start_stream()`, so failures in link-frequency retrieval or lane-rate validation do not stop upstream stream enable. Lane mapping is hardcoded 1:1, and host lane count is written as `num_data_lanes - 1`, matching hardware encoding but worth remembering when debugging.

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/Kconfig`
- Purpose: Build-time option for the Meson GE2D mem2mem accelerator.
- Important symbols/config: `CONFIG_VIDEO_MESON_GE2D` is tristate, depends on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_MESON || COMPILE_TEST`, and selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Dependencies/integration: Declares this as a V4L2 mem2mem video driver rather than a media-controller subdevice.
- Risks/study notes: No explicit dependency on reset/regmap helpers because those are core-kernel facilities, not Kconfig symbols.

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/Makefile`
- Purpose: Kernel build glue for the GE2D driver.
- Important symbols/config: Builds `ge2d.o` when `CONFIG_VIDEO_MESON_GE2D` is enabled.
- Dependencies/integration: Single-object implementation plus separate register header.
- Risks/study notes: None beyond standard Kbuild wiring.

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d-regs.h`
- Purpose: Register and bitfield definitions for the Meson GE2D 2D graphics engine.
- Important symbols/config: Covers global control (`GE2D_GEN_CTRL*`), source/destination clip/window/canvas registers, ALU blending/logic helpers, scaler/matrix registers, and format/color-map encodings used to map V4L2 pixel formats into hardware.
- Dependencies/integration: `ge2d.c` depends on these macros for direct regmap writes and for `FIELD_PREP`-based packing. The `GE2D_ALU_*` helper macros are especially central to copy/blend semantics.
- Risks/study notes: Many fields are reused across different modes, so register meanings are mode-sensitive. The header exposes scaling/matrix registers, but the current driver comments say scaling/colorspace conversion are not yet implemented.

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d.c`
- Purpose: V4L2 mem2mem driver for the Meson GE2D blit/format-conversion block, exposing OUTPUT and CAPTURE queues with crop/compose and flip/rotate controls.
- Important symbols/config: `formats[]` maps supported RGB-family FourCCs to GE2D format/map codes. `ge2d_hw_start()` performs full job programming: soft reset, DMA base/stride setup, format registers, crop/clip windows, ALU copy mode, and command launch. `ge2d_s_ctrl()` implements rotation by translating it into flip/XY-swap state and updating capture geometry.
- Dependencies/integration: Uses `v4l2_m2m`, `vb2_dma_contig`, `regmap`, a single IRQ, and a single clock/reset. It is self-contained and not part of the media-controller graph used by the C3 ISP pipeline.
- Risks/study notes: Several TODOs are explicit: no scaling, limited YUV support, no colorspace conversion, limited alpha handling. `ge2d_isr()` infers job completion from `!GE2D_GE2D_BUSY`; if interrupt behavior differs across SoCs, completion logic is fragile. Rotation changes capture dimensions, and `s_fmt`/control ordering matters because busy queues block some updates. There are a few obvious typos in log strings/comments (`bust`, flipped rev naming) but they do not change core behavior.

## `sources/bpf-next/drivers/media/platform/amphion/Kconfig`
- Purpose: Build-time option for the NXP Amphion VPU codec driver family.
- Important symbols/config: `CONFIG_VIDEO_AMPHION_VPU` is tristate, depends on mem2mem/media/video/mailbox support and `ARCH_MXC || COMPILE_TEST`, and selects media-controller, m2m, DMA-contig, and vmalloc helpers.
- Dependencies/integration: Enables a larger multi-file codec driver stack for encode/decode on i.MX8Q-class hardware.
- Risks/study notes: Only the top-level option is visible here; per-codec granularity is not exposed in this snippet.

## `sources/bpf-next/drivers/media/platform/amphion/Makefile`
- Purpose: Kernel build glue for the Amphion VPU driver.
- Important symbols/config: Aggregates many objects into `amphion-vpu.o`, including core/device/mailbox/V4L2 glue, RPC/message helpers, platform-specific files, codec-specific `vdec.o` and `venc.o`, and debug helpers.
- Dependencies/integration: Shows the driver is modularized across firmware protocol, hardware variants, and encode/decode frontends.
- Risks/study notes: The Makefile implies a substantial internal architecture, but behavior details are not visible without the referenced source files.
