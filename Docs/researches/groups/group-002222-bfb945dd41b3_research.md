## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.c`
Purpose: implements the OMAP3 ISP resizer subdevice, including register programming, crop/scale math, V4L2 pad ops, media link setup, buffer-driven streaming, and ISR handling.

Important symbols/configuration: hard limits for input/output sizes and ES-revision-specific output widths; `filter_coefs` provides fixed 4-tap/7-tap coefficient tables; `resizer_calc_ratios()` is the core sizing algorithm that clamps output, derives `res->ratio`, and rewrites the active crop to satisfy TRM equations exactly; `resizer_adjust_bandwidth()` programs SBL request pacing from `pipe->l3_ick`, `pipe->max_rate`, and requested frame period.

Dependencies: Linux media/V4L2 subdev APIs, OMAP ISP register helpers (`isp_reg_*`), `isp_video` queueing helpers, `isp_pipeline` state, and register/mask definitions from `ispreg.h`. It assumes external helpers such as `omap3isp_pipeline_set_stream()`, `omap3isp_sbl_enable()`, and `omap3isp_video_buffer_next()`.

Integration role: this is the scaler block between ISP pads and memory/video nodes. It accepts either memory or VP/CCDC/preview input, exposes one sink and one source pad, owns two `isp_video` nodes for m2m operation, and updates hardware both on stream start and deferred from IRQ when crop changes are requested mid-stream.

Risks: the ratio/crop path is mathematically dense and revision-sensitive; mistakes here can silently alter crop or violate hardware limits. Streaming state is split across `res->state`, `pipe->state`, DMA queue flags, and `applycrop`, so ordering bugs around underrun/restart are plausible. Address/offset alignment is hardware-critical, especially in memory mode where `crop_offset` is split between base address and `IN_START`.

Study notes: focus first on `resizer_calc_ratios()`, then `resizer_set_crop_params()`, then ISR/buffer flow (`resizer_video_queue()`, `resizer_isr_buffer()`, `resizer_set_stream()`). Those three areas explain nearly all user-visible behavior.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.h`
Purpose: declares the resizer’s public types, enums, and device state container.

Important symbols/configuration: `COEFF_CNT`, `struct isprsz_coef`, `struct resizer_ratio`, `struct resizer_luma_yenh`, pad indices `RESZ_PAD_SINK`/`RESZ_PAD_SOURCE`, and `struct isp_res_device`, which holds formats, crop state, DMA/video nodes, pending crop application, wait/stop synchronization, and the spinlock protecting active configuration against IRQ-time updates.

Dependencies: depends on `isp.h` types such as `struct isp_video` and `enum isp_pipeline_stream_state`, and on V4L2/media structs referenced through those headers.

Integration role: shared contract between the resizer implementation and the broader ISP driver. The `isp_res_device` layout explains why the `.c` file can bridge media entity, V4L2 subdev, and DMA queue state in one object.

Risks: the header declares `omap3isp_resizer_suspend()` and `omap3isp_resizer_resume()` but they are not defined in the visible `.c`; in this subset they are unresolved. Bitfield state like `applycrop:1` is compact but makes concurrent behavior harder to audit.

Study notes: read this before `ispresizer.c`; it defines the state machine surface and the meaning of `crop.request` versus `crop.active`.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.c`
Purpose: generic statistics-buffer core for OMAP3 ISP statistic engines (H3A AF, H3A AEWB, histogram-like blocks), covering DMA/coherent buffer management, buffer integrity checking, ioctl-time config, enable/disable state, ISR processing, and event delivery.

Important symbols/configuration: `MAGIC_SIZE`/`MAGIC_NUM` guard bytes, `AF_EXTRA_DATA`, and `NUM_H3A_RECOVER_BUFS` implement hardware-workaround logic. `isp_stat_buf_check_magic()` and `isp_stat_buf_insert_magic()` detect underrun/overflow/corruption at buffer edges. `omap3isp_stat_config()` computes inflated allocation sizes for H3A recovery cases. `__stat_isr()` is the central state machine for buffer completion, reprogramming, disable sequencing, and event emission.

Dependencies: DMA API, V4L2 event framework, `ispstat_ops` callbacks, pipeline frame counter from `isp_pipeline`, and stat-level locking via `stat->isp->stat_lock` plus `ioctl_lock`.

Integration role: this is the reusable middle layer used by concrete stat engines. It hides buffer lifecycle, buffer corruption detection, and most enable/disable transitions behind an `ops` table, so per-engine code only validates config, sets registers, reports busy, and optionally performs post-IRQ buffer processing.

Risks: there are many hardware workarounds and state flags (`configured`, `update`, `buf_processing`, `sbl_ovl_recover`, `buf_err`, `state`), so reasoning about transitions is nontrivial. Buffer ownership crosses IRQ context, DMA completion, and userspace copyout; the `locked_buf`/`active_buf` exclusion rules are essential. Allocation sizing is intentionally larger than nominal and tightly coupled to undocumented hardware quirks.

Study notes: start with `struct ispstat_ops` in the header, then trace `omap3isp_stat_config()`, `omap3isp_stat_enable()`, `isp_stat_try_enable()`, and `__stat_isr()`. The H3A-specific hacks dominate the design.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispstat.h`
Purpose: declares the generic statistics engine API, per-buffer metadata, callback ops, and engine state structure.

Important symbols/configuration: `STAT_MAX_BUFS`, event queue depth `STAT_NEVENTS`, buffer state constants, `struct ispstat_buffer`, `struct ispstat_ops`, `enum ispstat_state_t`, and `struct ispstat`. `ispstat_generic_config` standardizes the leading fields expected across userspace config structs.

Dependencies: Linux `omap3isp.h` UAPI types, V4L2 event types, and internal ISP/video headers.

Integration role: defines the plug-in contract used by concrete stat modules. The `ops` table makes this file the abstraction boundary between reusable control/buffer code and per-engine register programming.

Risks: `priv` and `recover_priv` are untyped `void *`, so correctness depends on each engine pairing the right config struct with the right callbacks. `buf_err`/`state` interactions are subtle and must match the `.c` logic exactly.

Study notes: the buffer struct plus `ops` callbacks are the key pieces; the rest of the `.c` file is largely a state machine around them.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.c`
Purpose: generic V4L2 video-node implementation for the OMAP3 ISP, handling format translation, vb2 queueing, media-pipeline startup/shutdown, buffer completion, selection forwarding, and file/ioctl operations.

Important symbols/configuration: the static `formats[]` table maps media-bus codes to memory pixel formats, bit widths, and bytes-per-pixel. `isp_video_mbus_to_pix()` and `isp_video_pix_to_mbus()` are the conversion core. Streaming is coordinated through `isp_video_buffer_queue()`, `isp_video_start_streaming()`, `omap3isp_video_buffer_next()`, `isp_video_streamon()`, and `isp_video_streamoff()`.

Dependencies: vb2 DMA-contig, media controller pipeline APIs, V4L2 subdev calls, OMAP ISP power helpers, and `isp_pipeline` state from the header. It also reaches into device-specific subdevs to discover the external source and `V4L2_CID_PIXEL_RATE`.

Integration role: this is the reusable capture/output node layer used by ISP functional blocks such as the resizer. It translates between user-facing video devices and subdev pad formats while also owning the pipeline state machine for start/stop and frame numbering.

Risks: streaming behavior differs between sensor-to-memory and memory-to-memory modes, and that split is encoded indirectly via `pipe->input`. Format checking happens against remote subdev active formats; mismatches reject stream start. There is a visible declaration/definition gap: `omap3isp_video_remote_pad()` is declared in the header but not defined in this subset.

Study notes: understand `formats[]`, then buffer queueing/completion, then `isp_video_streamon()` pipeline assembly. Most other ioctls are straightforward wrappers around those core paths.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.h`
Purpose: exposes video-node data structures, format metadata, pipeline state bits, DMA queue flags, and public video helpers.

Important symbols/configuration: `struct isp_format_info`, `enum isp_pipeline_stream_state`, `enum isp_pipeline_state`, `struct isp_pipeline`, `isp_pipeline_ready()`, `struct isp_buffer`, `enum isp_video_dmaqueue_flags`, `struct isp_video_operations`, `struct isp_video`, and `struct isp_video_fh`.

Dependencies: V4L2/media core headers plus forward declarations for ISP device types.

Integration role: central shared header for every ISP block that exposes a video node. It defines how pipeline readiness is computed and how buffer completion/state propagation is represented across modules.

Risks: pipeline state is a bitmask shared across contexts and modules; misuse can stall or mis-restart streaming. `struct isp_video` mixes media object state, queue state, and pipeline state, which is powerful but dense.

Study notes: `isp_pipeline_ready()` and `dmaqueue_flags` are the most important small helpers because several modules depend on their exact semantics.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/luma_enhance_table.h`
Purpose: raw numeric lookup table data, likely meant to be textually included into another array initializer for luminance enhancement programming.

Important symbols/configuration: no symbols are declared here; the file is just 128 comma-separated integer constants. Values span a mix of large packed values and small gain/offset-like values, implying register-encoded table contents rather than plain pixels.

Dependencies: none directly in this file; it relies on the including source to wrap it in an array declaration with the correct type/length.

Integration role: table asset rather than code. Its placement under `omap3isp` suggests use by an image-processing block, but this subset does not show the inclusion site.

Risks: no guard, no type, no comments about dimensions beyond the file header. It is easy to include with the wrong element type or expected length. The packed values are opaque without hardware docs.

Study notes: treat it as generated/static hardware tuning data, not logic.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/noise_filter_table.h`
Purpose: raw numeric lookup table data for a noise-filter block, intended for textual inclusion.

Important symbols/configuration: 64 comma-separated integers, first half mostly `16`, second half `31`. The regularity suggests a compact default transfer/threshold table.

Dependencies: none in-file; correctness depends entirely on the including array declaration and the consuming hardware block.

Integration role: static tuning asset for ISP image processing. No code path is visible here.

Risks: same inclusion hazards as the luma table: no type, no dimensions, no naming at point of use within this file. The meaning of each entry is undocumented in the subset.

Study notes: likely low-maintenance data, but worth locating the inclusion site if behavior tuning matters.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/omap3isp.h`
Purpose: shared bus/interface configuration header for OMAP3 ISP input links.

Important symbols/configuration: `enum isp_interface_type`; `struct isp_parallel_cfg` bitfields for sync/data polarity and BT.656; CCP2/CSI-2 lane and mode enums; `struct isp_csiphy_lane`, `struct isp_csiphy_lanes_cfg`, `struct isp_ccp2_cfg`, `struct isp_csi2_cfg`, and `struct isp_bus_cfg`.

Dependencies: only basic integer types.

Integration role: this is the configuration vocabulary for external camera bus setup. It gives higher-level ISP code a uniform way to describe parallel, CCP2, and CSI-2 ingress wiring and protocol mode.

Risks: heavy use of bitfields makes ABI/layout compiler-sensitive if ever exposed across boundaries; within the kernel it is usually fine, but callers still need to initialize carefully. The union is named explicitly because of older compiler behavior, which hints at portability constraints.

Study notes: useful as a schema/reference header; it contains no logic, only configuration shape.

## `sources/bpf-next/drivers/media/platform/ti/vpe/Makefile`
Purpose: Kbuild fragment for TI VPE/VIP-related media components.

Important symbols/configuration: config gates `CONFIG_VIDEO_TI_VPE`, `CONFIG_VIDEO_TI_VPDMA`, `CONFIG_VIDEO_TI_SC`, `CONFIG_VIDEO_TI_CSC`, `CONFIG_VIDEO_TI_VIP`; per-module object lists map each feature to a single translation unit. `ccflags-$(CONFIG_VIDEO_TI_VPE_DEBUG) += -DDEBUG` enables debug logging at compile time.

Dependencies: standard kernel Kbuild conventions.

Integration role: build-time composition point for the VPE scaler (`sc.o`), CSC (`csc.o`), VPE core, VPDMA, and VIP drivers.

Risks: none in logic, but the split into independent config symbols means helper libraries like `sc.o`/`csc.o` can be built separately from consumers, so symbol export/use must stay consistent.

Study notes: the module granularity here explains why `csc.c` and `sc.c` export symbols rather than being purely static helpers.

## `sources/bpf-next/drivers/media/platform/ti/vpe/csc.c`
Purpose: TI VPE/VIP color-space-converter helper library that selects and packs coefficient sets into shadow registers and maps the CSC register block.

Important symbols/configuration: nested structs `quantization`, `colorspace`, `encoding_direction`, `csc_coeffs` store 12-coefficient matrices for YUV<->RGB, 601/709, full/limited cases. `csc_set_coeff()` inspects source/destination `v4l2_format`, detects YUV-to-RGB or RGB-to-YUV, applies historical defaults for `V4L2_*_DEFAULT`, and writes six packed 32-bit register values. `csc_set_coeff_bypass()` sets `CSC_BYPASS` when conversion is unnecessary.

Dependencies: V4L2 format helpers (`v4l2_format_info()`, `v4l2_is_format_yuv()`, `v4l2_is_format_rgb()`), MMIO accessors, platform resources, and register macros from `csc.h`.

Integration role: reusable library for drivers that own a CSC hardware block. It does not itself program registers directly in `csc_set_coeff()`; instead it fills caller-provided shadow words, matching a “prepare payload then DMA/write later” architecture.

Risks: defaults deliberately differ from standards “for historical compatibility,” which is behaviorally important. Unsupported encodings silently fall back to 601/full-ish defaults instead of erroring. The function only distinguishes RGB vs YUV classes, not finer format constraints.

Study notes: trace `csc_set_coeff()` carefully; the coefficient selection policy is more important than the MMIO plumbing.

## `sources/bpf-next/drivers/media/platform/ti/vpe/csc.h`
Purpose: register definitions and public API for the CSC helper library.

Important symbols/configuration: `CSC_CSC00`..`CSC_CSC05` offsets, coefficient masks/shifts, `CSC_BYPASS`, `struct csc_data`, and public helpers `csc_dump_regs()`, `csc_set_coeff_bypass()`, `csc_set_coeff()`, `csc_create()`.

Dependencies: platform-device and resource types via forward usage in the struct and function signatures.

Integration role: shared hardware description for any TI driver using this CSC block, separating register layout from policy code in `csc.c`.

Risks: masks/shifts encode hardware ABI directly; any mismatch with packing in `csc_set_coeff()` would corrupt output. No abstraction exists for endian/packing beyond raw bit macros.

Study notes: keep this open while reading `csc.c`; the six 32-bit shadow words are just packed pairs from the 12-coefficient table.

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc.c`
Purpose: TI scaler helper library for selecting polyphase coefficient tables, programming scaler shadow registers, and mapping the scaler MMIO resource.

Important symbols/configuration: `sc_set_hs_coeffs()` chooses a horizontal coefficient bank based on effective post-decimation width ratio; `sc_set_vs_coeffs()` does the same for vertical scaling. `sc_config_scaler()` computes decimation, linear accumulator increments, optional RAV mode for strong vertical downscale, and populates multiple register groups (`sc_reg0`, `sc_reg8`, `sc_reg17`) plus derived offsets to specific shadow registers.

Dependencies: MMIO/platform APIs, register macros from `sc.h`, and large coefficient tables from `sc_coeff.h`.

Integration role: reusable math/packing layer for the TI scaler block. Like CSC, it fills caller-owned shadow register arrays rather than directly writing the live hardware block, which fits DMA-fed configuration pipelines.

Risks: ratio handling mixes fixed-point arithmetic, decimation, and special RAV mode; off-by-one errors would directly affect scaling correctness. `sc_config_scaler()` bypasses scaling when sizes match, but otherwise assumes linear scaling only. Register pointer arithmetic (`sc_reg9 = sc_reg8 + 1`, etc.) depends on the caller supplying correctly laid-out shadow memory.

Study notes: understand the decimation/RAV decision tree first, then the coefficient loaders. The helper is compact, but the arithmetic is hardware-specific.

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc.h`
Purpose: scaler register map, limits, runtime state container, and public helper declarations.

Important symbols/configuration: a large set of `CFG_SC*` offsets and field masks, feature bits like `CFG_SC_BYPASS`, `CFG_DCM_2X`, `CFG_DCM_4X`, `CFG_USE_RAV`; geometry limits `SC_MAX_PIXEL_WIDTH/HEIGHT`; coefficient-memory constants `SC_NUM_PHASES`, `SC_H_NUM_TAPS`, `SC_V_NUM_TAPS`, `SC_COEF_SRAM_SIZE`; and `struct sc_data` tracking mapped registers plus which coefficient SRAM contents are currently loaded.

Dependencies: platform-device/resource types through struct fields and function signatures.

Integration role: hardware contract layer for the scaler helper. Consumers of `sc.c` rely on these macros to understand the shadow register packing and coefficient SRAM dimensions.

Risks: register layout is dense and easy to misuse. `SC_COEF_SRAM_SIZE` and tap-alignment constants are ABI-critical for DMA payload sizing.

Study notes: this header is best read alongside `sc.c` and `sc_coeff.h`; by itself it mostly serves as a field dictionary.

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc_coeff.h`
Purpose: static polyphase coefficient ROM for the scaler helper, plus enums naming ratio buckets.

Important symbols/configuration: horizontal ratio enums `HS_*`, vertical ratio enums `VS_*`, and two large `static const u16` arrays: `scaler_hs_coeffs` and `scaler_vs_coeffs`. The tables are organized as phase-major luma/chroma coefficient sets sized from `SC_NUM_PHASES`, `SC_H_NUM_TAPS`, and `SC_V_NUM_TAPS`.

Dependencies: `SC_*` constants from `sc.h`.

Integration role: data backbone for `sc_set_hs_coeffs()` and `sc_set_vs_coeffs()`. The library does not derive coefficients dynamically; it only chooses among these precomputed banks.

Risks: the tables are huge, opaque, and indexed indirectly, so accidental enum/table-order mismatch would be catastrophic and hard to spot. Because the arrays are `static` in a header, every translation unit that includes this file gets a private copy; that is acceptable here because only `sc.c` appears to include it, but wider inclusion would bloat `.rodata`.

Study notes: treat this as hardware tuning data. The key thing to learn is the indexing scheme, not the individual values.
