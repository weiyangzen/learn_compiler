## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout.c`
Purpose: legacy OMAP V4L2 video-output driver that binds DSS overlays to a `video_device`, exposes format/crop/overlay ioctls, and runs streaming through `vb2` plus DSS interrupt-driven page flips.

Important symbols/configuration:
- `omap_formats[]` defines supported output pixel formats: `RGB565`, `RGB32`, `RGB24`, `YUYV`, `UYVY`.
- Module params `vid1_static_vrfb_alloc`, `vid2_static_vrfb_alloc`, and `debug` control VRFB preallocation and verbose logging.
- `omap_vout_try_format()`, `video_mode_to_dss_mode()`, `omapvid_setup_overlay()`, and `omapvid_init()` are the core format-to-overlay configuration path.
- `omap_vout_isr()` is the streaming hot path: complete current buffer, dequeue next one, compute target address, reprogram overlay, and apply DSS changes.
- `omap_vout_vb2_*` implements queue sizing, DMA address capture, optional VRFB preparation, stream start/stop, and cleanup.

Dependencies/integration:
- Depends on V4L2 core, `vb2_dma_contig`, DSS overlay/manager APIs, and VRFB helpers from `omap_vout_vrfb.*`.
- Uses utility policy from `omap_voutlib.*` for crop/window/default format behavior.
- Probe path enumerates DSS displays/overlays, enables displays, creates one or two V4L2 output nodes, and optionally enables VRFB on OMAP24xx/34xx.

Risks:
- Streaming and ISR logic are stateful and lock-sensitive; `cur_frm`, `next_frm`, `dma_queue`, and `first_int/field_id` transitions are easy regression points.
- Rotation support is explicitly incompatible with `RGB24` packed mode and depends on VRFB availability.
- Error paths in `start_streaming()` partially unwind live DSS state and queued buffers; changes here need careful verification.

Study notes:
- Read this together with `omap_voutdef.h` for state layout and `omap_vout_vrfb.c` for rotated-buffer handling.
- The driver maps V4L2 overlay concepts onto DSS manager settings such as chromakey, global alpha, and display timing-derived positioning.

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.c`
Purpose: VRFB support layer for rotated/mirrored OMAP video output, including hidden shadow-buffer allocation, DMA-based copies into VRFB views, and crop-offset math for rotated addressing.

Important symbols/configuration:
- `omap_vout_setup_vrfb_bufs()` requests up to `VRFB_NUM_BUFS` VRFB contexts, sizes the shadow buffer for worst-case tiled dimensions, and optionally preallocates backing memory.
- `omap_vout_vrfb_buffer_setup()` allocates/configures VRFB buffers on stream start and calls `omap_vrfb_setup()` per buffer.
- `omap_vout_prepare_vrfb()` performs the actual DMA interleaved copy from the user queue buffer into the VRFB view, then rewrites `queued_buf_addr[]` to the rotated VRFB physical address.
- `omap_vout_calculate_vrfb_offset()` computes the streaming start offset for crop/rotation/mirroring combinations, accounting for VRFB alignment and special YUV packing rules.

Dependencies/integration:
- Tied to `struct omap_vout_device` fields declared in `omap_voutdef.h`.
- Uses DMAEngine interleaved transfers, VRFB core APIs, and buffer alloc/free helpers from `omap_voutlib.c`.
- Called from `omap_vout.c` during buffer prepare, stream start, and offset calculation.

Risks:
- DMA setup assumes indexed buffers map directly to VRFB contexts; buffer-count/index discipline matters.
- Offset calculations are dense and format-specific; small arithmetic changes can misaddress rotated crops.
- DMA timeout/error handling terminates the channel and fails the queue path, so recoverability depends on upper-layer stream restart.

Study notes:
- The code distinguishes actual bytes per pixel from “virtual” VRFB pixel size via `ps`/`vr_ps`; that distinction is central to understanding YUYV/UYVY rotation.

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.h`
Purpose: compile-time interface for VRFB support routines used by the OMAP video-output driver.

Important symbols/configuration:
- Under `CONFIG_VIDEO_OMAP2_VOUT_VRFB`, exposes setup/release/buffer-prepare/offset functions.
- Otherwise provides no-op inline stubs so the main driver can compile without VRFB support.

Dependencies/integration:
- API surface is centered on `struct omap_vout_device`, `struct platform_device`, and `struct vb2_buffer`.
- Included by `omap_vout.c`; this is the compile-time seam between generic vout logic and optional VRFB implementation.

Risks:
- Behavior changes substantially when the config option is disabled: all VRFB hooks become inert, so rotation capability depends on callers also respecting `rotation_type`.

Study notes:
- Useful as the quickest map of which VRFB operations exist and when they are expected to run.

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutdef.h`
Purpose: shared definitions and per-device state for the OMAP V4L2 output driver and its VRFB path.

Important symbols/configuration:
- Size/format constants: `VID_MAX_WIDTH/HEIGHT`, `MAX_PIXELS_PER_LINE`, `VRFB_NUM_BUFS`, bytes-per-pixel macros.
- Driver enums: `dss_rotation`, `vout_rotaion_type`, and DMA channel state.
- Core structs: `vid_vrfb_dma`, `omapvideo_info`, `omap2video_device`, `omap_vout_buffer`, and especially `omap_vout_device`.
- Inline helpers `is_rotation_90_or_270()`, `is_rotation_enabled()`, and `calc_rotation()` encode rotation/mirroring policy.

Dependencies/integration:
- Pulls in `videobuf2-dma-contig`, V4L2 controls, DSS, VRFB, and DMAEngine headers.
- `omap_vout_device` aggregates V4L2 queue state, DSS overlay state, VRFB contexts, ISR queue bookkeeping, and crop/format configuration used across all `.c` files.

Risks:
- `omap_vout_device` mixes userspace-visible state, ISR-owned state, and VRFB resources; lifecycle bugs will usually involve this struct.
- `MAC_VRFB_CTXS` and `VRFB_NUM_BUFS` are both 4; callers implicitly rely on that consistency.

Study notes:
- Start here before reading `omap_vout.c`; nearly every field touched in ioctl/ISR paths is declared here.

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.c`
Purpose: utility library for crop/window negotiation, default format/window initialization, simple page-based buffer allocation, and DSS-version helpers.

Important symbols/configuration:
- Geometry helpers: `omap_vout_default_crop()`, `omap_vout_try_window()`, `omap_vout_new_window()`, `omap_vout_new_crop()`, `omap_vout_new_format()`.
- Buffer helpers: `omap_vout_alloc_buffer()` / `omap_vout_free_buffer()` allocate raw page-backed buffers and mark pages reserved.
- Platform helpers: `omap_vout_dss_omap24xx()` and `omap_vout_dss_omap34xx()` gate scaling rules and VRFB behavior.

Dependencies/integration:
- Exported GPL symbols used by the main vout driver and VRFB helper.
- Scaling/crop logic depends on DSS revision-specific constraints, especially 24xx/34xx resize limits and the 768-pixel OMAP2420 vertical-resize restriction.

Risks:
- The allocator uses low-level page allocation and `SetPageReserved`; it is specialized and not interchangeable with normal DMA APIs.
- Window/crop adjustment silently clamps requests; user-visible behavior depends on these policy choices.

Study notes:
- This file contains most of the non-hardware policy for “what geometry requests are allowed”.

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.h`
Purpose: public prototypes for the vout utility helpers.

Important symbols/configuration:
- Declares all crop/window/format helpers, raw buffer alloc/free helpers, and DSS version tests.

Dependencies/integration:
- Included by both `omap_vout.c` and `omap_vout_vrfb.c`; this is the common utility contract.

Risks:
- No compile-time documentation of allocator semantics beyond the names; callers must know these are page allocators, not generic DMA allocators.

Study notes:
- Minimal header; use it mainly to trace which helpers are shared across the subsystem.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/Kconfig`
Purpose: Kconfig entry for the OMAP3 ISP camera driver.

Important symbols/configuration:
- `CONFIG_VIDEO_OMAP3` is tristate, gated by `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `I2C`, OMAP3/IOMMU or `COMPILE_TEST`, `COMMON_CLK`, and `OF`.
- Selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, `MFD_SYSCON`, and `V4L2_FWNODE`.
- `CONFIG_VIDEO_OMAP3_DEBUG` enables debug messages and is consumed in the Makefile via `-DDEBUG`.

Dependencies/integration:
- Confirms this driver is media-controller based and uses contiguous VB2 memory plus firmware-node endpoint parsing.

Risks:
- `ARM_DMA_USE_IOMMU` is selected only when `OMAP_IOMMU` is present; DMA/IOMMU behavior is configuration-sensitive.

Study notes:
- Read this before analyzing probe code in `isp.c`; it explains why OF, media graph, and DMA-contig assumptions exist.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/Makefile`
Purpose: build wiring for the OMAP3 ISP driver.

Important symbols/configuration:
- `ccflags-$(CONFIG_VIDEO_OMAP3_DEBUG) += -DDEBUG` enables conditional debug code.
- `omap3-isp-objs` lists the subsystem composition: core, video node layer, CSI PHY/CSI2/CCP2, CCDC, preview, resizer, and statistics blocks.
- `obj-$(CONFIG_VIDEO_OMAP3) += omap3-isp.o` builds the aggregate module/object.

Dependencies/integration:
- Establishes `isp.c` as the core tied to multiple functional submodules.

Risks:
- Debug behavior depends on compile flags, not runtime parameters, for this subsystem.

Study notes:
- Useful for scoping the subsystem boundary and understanding that `ispccdc.c` is only one module in a larger media graph.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/cfa_coef_table.h`
Purpose: raw coefficient table data for ISP CFA processing.

Important symbols/configuration:
- Contains four large brace-delimited coefficient arrays only; no symbols or comments explaining consumers in this excerpt.
- Data appears organized as repeated numeric kernels/patterns, likely intended for static inclusion into another compilation unit.

Dependencies/integration:
- No direct includes or declarations here; integration depends entirely on the including source file, which is not shown.

Risks:
- As a header with bare initializer fragments, it is format-sensitive and only valid in the exact include context expected by its consumer.

Study notes:
- Treat this as binary-tuning payload, not logic. To understand semantics, the including source file is required.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/gamma_table.h`
Purpose: raw default gamma lookup table data for ISP components.

Important symbols/configuration:
- Contains a long monotonic 8-bit table from `0` to `255`, with repeated values in the upper range indicating nonlinear gamma shaping.
- Like `cfa_coef_table.h`, this is a header fragment intended to be embedded in another object definition.

Dependencies/integration:
- No symbol names or consumers are visible here; semantics depend on the include site.

Risks:
- Header-fragment style means accidental standalone inclusion or formatting edits can break compilation or alter image-processing behavior silently.

Study notes:
- This is static tuning data; analysis beyond table shape requires the consumer code.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.c`
Purpose: core OMAP3 ISP driver that owns clocks, MMIO/resource mapping, IRQ handling, power management, media-graph registration, async sensor binding, and pipeline stream orchestration.

Important symbols/configuration:
- `isp_res_maps[]` maps ISP revision IDs to sub-block MMIO offsets and PHY type.
- `isp_xclk_*` implements two ISP-provided external clocks (`cam_xclka`/`cam_xclkb`) as clk providers backed by ISP divider registers.
- `isp_isr()` is the top-level IRQ dispatcher for CSI2, CCP2, CCDC, preview, resizer, AEWB/AF/hist, plus SBL overflow handling.
- `omap3isp_pipeline_set_stream()` and helpers enable/disable full media pipelines by walking upstream entities and synchronizing module stop conditions.
- Probe path reads revision, resets hardware, attaches IOMMU, registers entities/links, parses OF endpoints, and registers async subdevices.

Dependencies/integration:
- Deeply tied to V4L2 media-controller infrastructure, async notifier/fwnode graph parsing, OMAP DSS/IOMMU/clock/regulator/syscon APIs, and all submodule drivers listed in the Makefile.
- `isp_parse_of_endpoints()` bridges DT endpoints into `isp_bus_cfg` structures used later for media links and interface configuration.
- PM callbacks split work across `prepare/suspend/resume/complete` to stop pipelines before sensor suspend while preserving clock dependencies.

Risks:
- Probe/remove unwind is complex: clocks, reset state, IOMMU mapping, entity registration, notifier registration, and module init all have layered cleanup.
- Pipeline disable tolerates stop failures but marks entities or whole ISP as needing reset; regressions may appear only on repeated start/stop cycles.
- Resource map selection is revision-dependent; wrong offsets would corrupt all MMIO access.

Study notes:
- This file is the subsystem control plane. Read it before module files to understand ownership, lifetimes, and graph topology.
- The distinction between ISP refcounting (`omap3isp_get/put`) and per-pipeline stream state is important.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.h`
Purpose: central shared header for OMAP3 ISP core types, enums, register accessors, and cross-module APIs.

Important symbols/configuration:
- Enumerates MMIO regions, SBL resources, subclock resources, revision IDs, and PHY types.
- Defines `struct isp_device`, which aggregates MMIO bases, clocks, notifier/media state, IOMMU mapping, submodule instances, and resource bitmasks.
- Provides inline register access helpers: `isp_reg_readl()`, `isp_reg_writel()`, `isp_reg_clr()`, `isp_reg_set()`, `isp_reg_clr_set()`.
- Declares pipeline, clock/resource, and entity-registration APIs used across the subsystem.

Dependencies/integration:
- Pulls in media entity/async/V4L2 core plus all major internal module headers.
- `struct isp_async_subdev` stores parsed bus configuration per remote sensor endpoint.

Risks:
- `isp_device` is the shared mutable backbone of the subsystem; many concurrency and lifetime rules are only implicit in callers.
- Raw `__raw_readl/__raw_writel` accessors mean ordering/flush behavior must be handled by higher-level code such as `omap3isp_flush()`.

Study notes:
- Best reference for subsystem topology and ownership.
- The helper `isp_pad_buffer_type()` is a small but useful clue for how pads map to capture/output video node types.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.c`
Purpose: implementation of the CCDC capture front-end block, covering format negotiation, crop handling, bridge/sync configuration, memory output, LSC/FPC/clamp/black-comp/A-law controls, streaming state, and ISR-driven buffer progression.

Important symbols/configuration:
- `ccdc_fmts[]` enumerates supported sink media bus formats: grayscale, Bayer 8/10/12-bit, and YUYV/UYVY.
- LSC path is substantial: `ccdc_lsc_validate_config()`, `__ccdc_lsc_enable()`, `ccdc_lsc_config()`, `ccdc_lsc_isr()`, and request/free-queue machinery manage DMA-backed tables and reconfiguration at frame boundaries.
- `ccdc_configure()` programs bridge mode, sync polarity, Bayer pattern registers, crop/output formatter, video port, and memory write format based on active pad formats and pipeline routing.
- `ccdc_vd0_isr()` / `ccdc_vd1_isr()` implement frame-boundary state transitions, underrun recovery, singleshot emulation, and coordinated CCDC/LSC stopping.
- V4L2 subdev ops cover pad format/crop negotiation, private ioctl `VIDIOC_OMAP3ISP_CCDC_CFG`, and event subscription for `V4L2_EVENT_FRAME_SYNC`.

Dependencies/integration:
- Uses core services from `isp.c`/`isp.h`: SBL control, subclock control, bridge configuration, pipeline state, and buffer/video helpers.
- Tied to `isp_video` for memory-output queuing and to sensor/subdevice bus config for parallel-shift and BT.656 behavior.
- Registers as both a subdevice and a capture video node, and participates in media links to preview, resizer, H3A, histogram, and external input blocks.

Risks:
- LSC request lifecycle mixes workqueues, spinlocks, coherent DMA buffers, and frame-interrupt sequencing; this is a high-risk maintenance area.
- Stopping logic is multi-stage (`CCDC_STOP_*` plus `LSC_STATE_*`) and differs between BT.656 and external-sync modes.
- Format negotiation intentionally fakes some OF-pad YUV behavior to abstract bridge conversion; consumer expectations must match that abstraction.

Study notes:
- The most important mental model is that CCDC can output simultaneously to memory, preview path, and resizer, but the core currently restricts pipeline output combinations.
- `ccdc_try_format()` and `ccdc_try_crop()` define the user-visible pad contract; `ccdc_configure()` shows how that contract maps to registers.

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccdc.h`
Purpose: public definitions for the CCDC module’s state, constants, and exported functions.

Important symbols/configuration:
- Input/output routing enums and flags: `CCDC_INPUT_*`, `CCDC_OUTPUT_*`.
- LSC and stop-state machines: `enum ispccdc_lsc_state`, `CCDC_STOP_*`, and event bits `CCDC_EVENT_*`.
- Pad numbering: `CCDC_PAD_SINK`, `CCDC_PAD_SOURCE_OF`, `CCDC_PAD_SOURCE_VP`.
- `struct isp_ccdc_device` stores active formats/crop, output video node, control state, FPC/LSC resources, underrun/stream state, and locking primitives.

Dependencies/integration:
- Includes userspace API definitions from `<linux/omap3isp.h>`, workqueue support, and `ispvideo.h`.
- Exported functions cover init/cleanup, entity registration, busy/ISR handling, context restore, and max-rate calculation.

Risks:
- `struct isp_ccdc_device` includes state touched from ioctl context, IRQ context, and workqueue context; reading the struct layout is necessary to follow synchronization.
- The bitfield-heavy stop-state definitions are compact but easy to misuse if extended.

Study notes:
- This header is the quickest way to understand which parts of `ispccdc.c` are intended to be externally callable versus purely internal.
