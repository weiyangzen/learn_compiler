## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.c`
Implements `amvdec_ops` for the Meson HEVC/VP9 decode block: firmware DMA load, stream-buffer setup, esparser routing, clock/power/isolation sequencing, and start/stop glue around per-codec `codec_ops`. Key dependencies are DOS/HEVC register helpers, AO power `regmap`, DMA-coherent firmware staging, and revision checks for `G12A`/`SM1` extra clocks and alternate power bits. Main risks are tight hardware ordering assumptions, polling without delay in firmware DMA completion, static firmware staging locals that look unnecessary/shared, and asymmetry in cleanup paths if later revisions change clock or power requirements.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.h`
Thin declaration header exporting `vdec_hevc_ops` and including the shared `vdec.h` types. Its role is to let platform tables bind VP9/HEVC-capable formats to the HEVC engine implementation. Study note: no local policy here; all behavior lives in `vdec_hevc.c`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.c`
Defines SoC-specific `amvdec_format` tables and `vdec_platform` instances mapping V4L2 compressed formats to decode engine ops, codec ops, limits, capture pixel formats, and firmware blobs. Integration-wise this is the capability matrix for GXBB/GXL/GXLX/GXM/G12A/SM1, and `MODULE_FIRMWARE()` keeps the firmware ABI visible to module tooling. Risks are table drift across revisions, duplicated entries that are easy to mis-edit, and the fact that VP9 always routes through `vdec_hevc_ops` while H264/MPEG use `vdec_1_ops`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_platform.h`
Declares revision enum values and the `vdec_platform` descriptor carrying format table pointer, count, and hardware revision. This is the shared contract consumed by probe/startup code and revision-gated logic such as the HEVC power path. Study note: revisions are semantic switches, not just identifiers.

## `sources/bpf-next/drivers/staging/media/sunxi/Kconfig`
Top-level staging-media menu gate for Allwinner Sunxi media drivers. It only exposes child Kconfig files for Cedrus and sun6i-isp when `VIDEO_SUNXI` is enabled, so integration is purely configurational. Risk is minimal; it is a visibility wrapper, not a build selector itself.

## `sources/bpf-next/drivers/staging/media/sunxi/Makefile`
Top-level build dispatch for Sunxi staging media, adding `cedrus/` and `sun6i-isp/` subdirs behind their config symbols. Integration role is straightforward Kbuild aggregation. No runtime risk; only build composition.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/Kconfig`
Declares `VIDEO_SUNXI_CEDRUS` as a tristate stateless VPU decoder with V4L2 mem2mem, DMA-contig, media controller, SRAM, OF, reset, and DMA dependencies. This config materially defines the subsystem contract: a request-based V4L2 decoder, not a stateful codec API. Study note: selected features explain many code choices later, especially requests and media-controller setup.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/Makefile`
Builds `sunxi-cedrus.o` from core, video, hardware, dispatch, and codec-specific compilation units. This reflects a layered structure: front-end driver, queue/control logic, hardware helpers, and per-codec register programming. Risk is only linkage completeness if new codec files are added inconsistently.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.c`
Main platform driver and userspace-facing V4L2 device setup for Cedrus: control validation/registration, file open/release, request validation, mem2mem/media-device registration, DT variant matching, and runtime PM binding. Important symbols are `cedrus_controls[]`, `cedrus_try_ctrl`, SoC `cedrus_variant` capability bitmasks, and `cedrus_dt_match`; dependencies include V4L2 requests, mem2mem, media controller, and `cedrus_hw_*`. Main risks are capability-dependent control exposure complexity, buffer/request validation relying on exactly one request buffer, and variant tables being the sole source of codec/bit-depth feature truth.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus.h`
Central Cedrus type header defining capability flags, per-codec run/control structs, per-buffer private storage, per-context state, codec op vtable, device struct, and many helper inlines for DMA addresses and reference-buffer lookup. It is the internal ABI across all Cedrus source files. Study notes: `cedrus_ctx.bit_depth` drives H.265 10-bit sizing, `cedrus_buffer` carries codec-private side buffers, and helper address math assumes single-plane vb2 DMA layout with plane offsets derived from format geometry.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.c`
Implements the mem2mem `device_run` dispatcher: fetch source/destination buffers, apply request controls, populate a `cedrus_run` union from control payloads based on source pixelformat, copy metadata, program destination format, call codec `setup`, then arm watchdog and trigger decode. This is the integration bridge between V4L2 requests and codec-specific hardware programming. Risk areas are silent dependence on required controls being present, source-format switch expansion burden, and setup failure leading directly to job ավարտ with error.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_dec.h`
Single-function header exporting `cedrus_device_run`. It exists to decouple the mem2mem dispatch entrypoint from `cedrus.c` and `cedrus_video.c`. No logic beyond interface declaration.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h264.c`
Programs the H.264 engine: SRAM tables, DPB/framebuffer list, ref lists, scaling matrices, pred-weight tables, slice/header registers, side-buffer allocation, IRQ handling, and trigger/start-stop hooks. Important details are `CEDRUS_H264_FRAME_NUM`, dynamic MV-col buffer sizing per capture buffer, large-frame extra DRAM buffers, and explicit bit flushing instead of `VLD_OFFSET` due to observed corruption. Risks are abundant hardware quirks captured by `FIXME`s, dependence on userspace-provided stateless controls being internally coherent, and side-buffer lifetime coupled to capture queue contents.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h265.c`
Programs HEVC decode: SRAM frame-info/reference/pred-weight tables, tile and entry-point handling, slice-header register encoding, bitstream skip/show logic, 10-bit extra output sizing, and per-buffer MV-col plus per-context neighbor/entry-point allocations. Key symbols include fixed side-buffer sizes, `cedrus_h265_2bit_size`, low-delay detection, and the explicit requirement that `num_entry_point_offsets` match the controls array length. Risks are hardware-derived magic buffer sizes, strict dependence on `data_byte_offset` semantics and padding-bit parsing, and extra complexity for tiles/WPP/10-bit paths where buffer size or addressing mistakes would be fatal.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.c`
Handles low-level hardware lifecycle: engine mode selection by source format/width, destination format register programming, IRQ completion path, watchdog reset, runtime suspend/resume, resource probing, SRAM claim, reserved memory attachment, clocks/reset, register mapping, and PM bootstrap. Integration-wise this is the shared substrate every codec relies on. Main risks are hardcoded memory-bus assumptions (`FIXME` on DDR width), reset/watchdog bluntness, and resource setup order tightly bound to Sunxi platform conventions.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_hw.h`
Declares shared hardware helpers for engine enable/disable, destination format programming, PM, probe/remove, and watchdog. It formalizes the boundary between codec code and common hardware lifecycle. Study note: codec units are expected to call `cedrus_engine_enable` during `setup`, not at stream start.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_mpeg2.c`
Implements MPEG-1/2 stateless setup by loading quant matrices, picture headers, coded/bounds sizes, reference/output buffer addresses, VLD addresses, and interrupt enables, then triggering the MPEG engine. Compared with H.264/H.265 it is much simpler and has no per-stream side-buffer allocation. Risk is mainly register programming correctness and reference timestamp lookup; there is no codec-specific `start/stop`, so stream lifecycle is minimal.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_regs.h`
Register and bitfield definition header for Cedrus MPEG/H264/H265/VP8 engines plus common output/format registers. It is effectively the hardware programming ABI for the driver, with many `SHIFT_AND_MASK_BITS` helpers and address-encoding macros that capture bus-specific register packing. Study note: a large share of correctness across codec files depends on these macros matching silicon quirks exactly.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_video.c`
Owns format enumeration/selection, buffer queue ops, streaming start/stop, per-format size calculation, codec selection from output format, and V4L2 ioctl table for the Cedrus mem2mem video node. Important pieces are `cedrus_formats[]`, `cedrus_prepare_format`, dynamic propagation from OUTPUT to CAPTURE, request-only source queue configuration, and H264/HEVC hold-capture-buffer support. Risks include format-change rules being subtle around dynamic resolution, sizeimage math being part of the userspace ABI, and codec selection implicitly tied only to OUTPUT pixelformat.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_video.h`
Declares `cedrus_format`, ioctl ops, queue init, and format reset/prepare helpers. It is the small interface shared between the core driver and video-layer code. No policy beyond exposing the queue/format helpers.

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_vp8.c`
Implements VP8 on the shared H.264 engine, including a large precomputed probability table, header bit parsing through hardware bit-read triggers, probability-buffer updates, frame/ref programming, loop-filter/segment/QP register setup, and coherent entropy-buffer allocation. The key integration quirk is that it intentionally replays header parsing even though userspace already parsed stateless controls, because the hardware seems to need internal state side effects. Risks are the reverse-engineered magic offsets/table layout, duplicated spec constants, and comments explicitly noting behavior that is not well understood.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/Kconfig`
Declares the Sun6i ISP driver as a V4L platform/media-controller driver with DMA, PM, clk, regmap-mmio, and VB2 dependencies. The config makes clear this is a capture/ISP pipeline driver, not a codec. Minimal risk beyond build dependency correctness.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/Makefile`
Builds the ISP core from top-level, processor, capture, and params units into `sun6i-isp.o`. This mirrors the runtime split between pipeline control, capture output, and parameter input. No runtime logic here.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.c`
Top-level sun6i ISP platform driver: coherent table allocation for load/save/LUT/DRC/stats, V4L2/media-device setup, interrupt handling, state-sync orchestration, resource/clock/reset/IRQ/PM setup, and variant/DT binding. Important design point is the explicit load-buffer state machine: capture/params changes are staged in memory and latched by hardware on `PARA_READY`/`PARA_LOAD`. Risks are strong dependence on ISR chronology assumptions, multiple coherent tables sized purely by variant constants, and runtime PM/clock exclusivity being mandatory for correct startup.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.h`
Core ISP header defining device, table, V4L2 wrapper, variant, and buffer structs plus helper declarations for load-table access and state updates. It is the internal ABI across capture/proc/params units. Study note: the device is organized around shared DMA tables and three major subcomponents: `proc`, `capture`, and `params`.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.c`
Implements the capture video node: supported output formats, size/stride programming into the load table, queue/state machine for pending/current/complete buffers, vb2 ops, video-device ioctls/fops, and immutable media link from ISP processor to capture. Integration-wise it consumes processor dimensions and load-buffer sync events to push completed frames out with timestamps/sequence numbers. Risks are the custom three-slot buffer state machine, alignment assumptions for stride/address math, and hard validation that capture and processor dimensions match because no crop/scale path exists here.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.h`
Declares capture format/state structs, dimension/format helpers, state-update hooks, and setup/cleanup. Important symbols are capture dimension limits and `sun6i_isp_capture_state` with `pending/current/complete` pointers. Study note: the `#undef current` hints at name collision avoidance with kernel macros.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.c`
Implements the metadata-output params node that feeds ISP configuration blobs, along with default parameter programming, per-module register configuration into the load table, queue/state handling, and a simple V4L2 meta interface exposing `V4L2_META_FMT_SUN6I_ISP_PARAMS`. Key points are `sun6i_isp_params_config_default`, module-specific writers like Bayer/BDNF, and the rule that queued params become active on a later frame boundary via the shared state machine. Risks are partial-module support, dependence on userspace-provided struct layout from `uapi/sun6i-isp-config.h`, and no deep validation of config contents before writing hardware-facing tables.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.h`
Declares params state, params node wrapper, and configure/state/setup APIs. It defines the minimal shared contract for the metadata control path. No direct logic beyond struct layout and function declarations.

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.c`
Implements the ISP processor subdevice: media-bus format support, async remote-source discovery/linking for CSI inputs, stream start/stop with runtime PM and hardware configuration, IRQ enable/clear, and subdev pad/video ops. Integration role is central: it bridges external sensor/CSI subdevs to the internal ISP, then coordinates tables, params, and capture setup when streaming begins. Risks are reliance on a single remote source pad, very limited format set, no scaling/cropping logic here, and enable/disable sequencing that must stay consistent with the shared state-update mechanism.
