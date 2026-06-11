## `sources/bpf-next/drivers/media/platform/qcom/venus/venc.c`
- Purpose: Qualcomm Venus V4L2 mem2mem encoder implementation. It exposes an encoder `/dev/video*`, negotiates raw NV12 input vs encoded capture formats, manages vb2 queues, and translates V4L2 state into HFI firmware properties.
- Important symbols: `venc_formats`, `find_format*()`, `venc_ioctl_ops`, `venc_vb2_ops`, `venc_hfi_ops`, `venc_set_properties()`, `venc_init_session()`, `venc_start_streaming()`, `venc_encoder_cmd()`. `venc_set_properties()` is the main codec/control-to-firmware bridge.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig APIs, runtime PM, `hfi_*` session/property calls, and many `venus_helper_*()` utilities from local Venus core/helper code. It also depends on `venc_ctrl_init()` from `venc_ctrls.c` for control state population.
- Integration role: one encoder session is created per open (`hfi_session_create()`), then format setup, buffer requirement queries, stream start, HFI callbacks, and PM are all coordinated through `struct venus_inst`.
- Risks/study notes: format negotiation enforces multiple alignment stages (`128`, `32`, then even width/height), so user-visible sizes may change substantially. `V4L2_ENC_CMD_STOP` is implemented by sending an EOS-marked dummy input buffer, which is subtle statefully. Property setup branches on both codec and HFI generation; audit those paths together with the control defaults in `venc_ctrls.c`.

## `sources/bpf-next/drivers/media/platform/qcom/venus/venc.h`
- Purpose: minimal encoder-local header.
- Important symbol: `int venc_ctrl_init(struct venus_inst *inst);`
- Integration role: lets `venc.c` initialize the encoder control handler while keeping control implementation in `venc_ctrls.c`.
- Study note: no structs or constants live here; the actual encoder data model is elsewhere (`core.h` / helper headers).

## `sources/bpf-next/drivers/media/platform/qcom/venus/venc_ctrls.c`
- Purpose: defines encoder V4L2 controls, stores them in `inst->controls.enc`, and applies a small subset dynamically while streaming.
- Important symbols: `venc_calc_bpframes()` derives P/B-frame counts from GOP settings; `dynamic_bitrate_update()` pushes live bitrate changes; `venc_op_s_ctrl()` is the main control switch; `venc_ctrl_init()` registers the control set and defaults.
- Dependencies: V4L2 controls framework, `hfi_session_set_property()`, Venus core/version helpers (`IS_V4`, `IS_V6`), and the encoder control storage embedded in `struct venus_inst`.
- Integration role: this file populates state that `venc_set_properties()` later translates into HFI properties when a session starts or restarts.
- Risks/study notes: several controls are accepted and stored here but are not visibly applied in `venc_set_properties()` in the provided subset, so tracing “registered -> stored -> sent to firmware” is important. Live updates are inconsistent by design: bitrate/header/LTR/keyframe operations may hit firmware immediately, while most others only matter on stream start.

## `sources/bpf-next/drivers/media/platform/raspberrypi/Kconfig`
- Purpose: top-level menu aggregator for Raspberry Pi media platform drivers.
- Important configuration: sources `pisp_be/Kconfig` and `rp1-cfe/Kconfig`.
- Integration role: purely build/menu plumbing; no runtime behavior.

## `sources/bpf-next/drivers/media/platform/raspberrypi/Makefile`
- Purpose: top-level build aggregator for Raspberry Pi media drivers.
- Important configuration: unconditionally descends into `pisp_be/` and `rp1-cfe/`.
- Integration role: ties both Raspberry Pi media subdirectories into the kernel build.

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/Kconfig`
- Purpose: Kconfig entry for the Raspberry Pi PiSP Back End ISP driver.
- Important configuration: `CONFIG_VIDEO_RASPBERRYPI_PISP_BE` depends on platform V4L2/media support and `PM`, and selects media-controller plus vb2 DMA-contig support.
- Integration role: gates compilation of the `pisp-be` module.

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/Makefile`
- Purpose: build rule for the PiSP Back End driver.
- Important configuration: builds `pisp-be.o` from `pisp_be.o` when `CONFIG_VIDEO_RASPBERRYPI_PISP_BE` is enabled.
- Integration role: single-object module packaging.

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be.c`
- Purpose: multi-node V4L2/media driver for Raspberry Pi’s PiSP Back End ISP block. It exposes several input/output video nodes plus a config metadata node, collects buffers into hardware jobs, validates/sanitizes configuration, and submits tiled work to the ISP.
- Important symbols: `enum pispbe_node_ids`, `node_desc[]`, `struct pispbe_node`, `struct pispbe_job_descriptor`, `struct pispbe_dev`, `pispbe_prepare_job()`, `pispbe_schedule()`, `pispbe_isr()`, `pisp_be_validate_config()`, and the per-node vb2/ioctl helpers. `pispbe_queue_job()` is the hardware submission point.
- Dependencies: V4L2/media-controller core, vb2 DMA-contig, runtime PM/clock/IRQ APIs, `uapi/linux/media/raspberrypi/pisp_be_config.h`, and the local format table in `pisp_be_formats.h`. It also uses coherent DMA memory to cache copied config buffers.
- Integration role: acts as a media subdevice plus eight `/dev/video*` endpoints. Userspace provides image/meta buffers and BE tile configs; the driver copies configs, translates/overrides DMA addresses and enable bits, and drives the hardware queue/interrupt loop.
- Risks/study notes: buffer/job assembly spans multiple nodes and list heads; that cross-node coordination is the main place to audit for locking/order issues. The driver intentionally copies most config words straight from userspace while only sanitizing addresses/enables, so config validation boundaries matter. `stop_streaming()` may return buffers out of order by comment. Wallpaper-format output size validation is explicitly TODO.

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be_formats.h`
- Purpose: central format table for PiSP BE image and metadata formats.
- Important symbols: `struct pisp_be_format`, `supported_formats[]`, `meta_out_supported_formats[]`, `PISPBE_MAX_PLANES`, and `plane_factor[]` using `P3(x)` fixed-point-by-8 sizing factors.
- Dependencies: V4L2 pixel/color-space definitions.
- Integration role: used by BE format negotiation and plane-size calculations in `pisp_be.c`.
- Risks/study notes: the `P3()` macro is fed fractional constants such as `0.25` and `0.5`; that works via compile-time conversion but is stylistically fragile. Color-space policy is permissive for RGB/YUV outputs (`V4L2_COLORSPACE_MASK_ALL_SRGB`) and strict RAW for Bayer/greyscale.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/Kconfig`
- Purpose: Kconfig entry for the RP1 Camera Front End capture driver.
- Important configuration: `CONFIG_VIDEO_RP1_CFE` depends on `VIDEO_DEV` and `PM`, and selects subdev/media-controller/vb2 DMA-contig and `V4L2_FWNODE`.
- Integration role: gates compilation of the `rp1-cfe` module.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/Makefile`
- Purpose: build rule for the RP1 CFE module.
- Important configuration: links `cfe.o`, `csi2.o`, `pisp-fe.o`, and `dphy.o` into `rp1-cfe.o`.
- Integration role: shows the driver is split into top-level orchestration, CSI-2 DMA, FE processing, and D-PHY control.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-fmts.h`
- Purpose: shared format database for RP1 CFE/CSI2/FE paths.
- Important symbols: `formats[]` entries map V4L2 fourccs to media-bus codes, bit depth, CSI-2 datatype (`csi_dt`), FE eligibility flags, and optional remaps to 16-bit or PiSP-compressed outputs.
- Dependencies: `cfe.h` flags/remap indexes and MIPI CSI-2 datatype definitions.
- Integration role: used for V4L2 format enumeration, link validation, routing, CSI-2 datatype lookup, and FE compressed/remapped format selection.
- Risks/study notes: some entries have `csi_dt == 0` and are therefore not suitable for CSI-2 datatype fallback logic. The remap arrays are central to understanding how raw packed sensor formats become FE-friendly 16-bit or compressed formats.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe-trace.h`
- Purpose: tracepoint definitions for buffer lifecycle, job scheduling, frame timing, and CSI2/FE IRQ state.
- Important symbols: `TRACE_EVENT(cfe_buffer_queue)`, `cfe_buffer_complete`, `cfe_frame_start/end`, `cfe_prepare_next_job`, `csi2_irq`, `fe_irq`, plus the `DECLARE_EVENT_CLASS` reuse for buffer events.
- Dependencies: kernel tracepoint infrastructure and vb2 buffer structs.
- Integration role: enabled by `#define CREATE_TRACE_POINTS` in `cfe.c`; gives the driver observability without changing hot-path logic.
- Risks/study notes: `TRACE_INCLUDE_FILE` hardcodes a relative path, so file relocation would require matching trace include maintenance. CSI2 status flag macros are duplicated here from `csi2.c`, which is convenient for tracing but another place to keep synchronized.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.c`
- Purpose: top-level RP1 Camera Front End driver tying together source subdevice discovery, CSI-2 DMA channels, optional PiSP FE processing, V4L2 video/meta nodes, media links, vb2 queues, and interrupt-driven job scheduling.
- Important symbols: `enum node_ids`, `node_desc[]`, `struct cfe_node`, `struct cfe_device`, state-bit helpers (`check_state`, `set_state`, `clear_state`), scheduling helpers (`cfe_check_job_ready()`, `cfe_prepare_next_job()`), IRQ handlers (`cfe_sof_isr()`, `cfe_eof_isr()`, `cfe_isr()`), stream control (`cfe_start_channel()`, `cfe_start_streaming()`), async notifier setup, and media link notification.
- Dependencies: V4L2 async/media-controller/vb2 DMA-contig, debugfs, runtime PM, CSI2/DPHY/FE submodules, tracepoints, and Raspberry Pi FE config/statistics UAPI.
- Integration role: this is the orchestration layer. It registers the video nodes, links them to CSI2 and FE subdevices, derives CSI-2 VC/DT routing from the remote sensor, keeps all enabled nodes buffer-synchronized, and submits combined CSI2/FE work only when every enabled stream has a buffer.
- Risks/study notes: the FS/FE ordering logic is subtle and central; it handles missing/overlapped interrupts and can mark orphaned frames as errors. Visible code risk: `cfe_calc_meta_format_size_bpl()` computes `meta.buffersize` using `f->fmt.pix.bytesperline` rather than `f->fmt.meta.bytesperline`, which looks inconsistent. Visible code risk: `cfe_notify()` skips nodes when `NODE_REGISTERED` is set, which appears inverted if the intent is to deliver events to registered video nodes.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.h`
- Purpose: shared RP1 CFE public header for format metadata and helper declarations.
- Important symbols: `enum cfe_remap_types`, `CFE_FORMAT_FLAG_*`, `struct cfe_fmt`, `cfe_default_format`, and lookup/remap helpers.
- Integration role: used by `cfe.c`, `csi2.c`, and `pisp-fe.c` to share format semantics.
- Study note: this header is intentionally small; runtime state structs are private to implementation files.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.c`
- Purpose: RP1 CSI-2 DMA/bridge subdevice implementation. It programs RX channels, DMA addresses, optional remap/compression modes, routing, and IRQ/error handling.
- Important symbols: register definitions, `csi2_isr()`, `csi2_set_buffer()`, `csi2_set_compression()`, `csi2_start_channel()`, `csi2_stop_channel()`, `csi2_open_rx()`, `csi2_close_rx()`, and the subdev state/routing ops (`csi2_init_state()`, `csi2_pad_set_fmt()`, `csi2_set_routing()`).
- Dependencies: `dphy.*`, shared `cfe` format helpers, debugfs, runtime PM, tracepoints, and vb2 DMA address helpers.
- Integration role: exposes the CSI-2 receiver as a stream-aware subdevice feeding video nodes directly or the FE input. It also owns error accounting and debugfs dumps.
- Risks/study notes: buffer programming writes address/stride/length in 16-byte units (`>> 4`), so alignment assumptions are hardware-visible. Source-pad format changes are tightly constrained to sink code, 16-bit remap, or compressed remap only. Error tracking is off unless `track_csi2_errors` module param is enabled.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/csi2.h`
- Purpose: shared interface/header for the CSI-2 submodule.
- Important symbols: pad/channel counts, `enum csi2_mode`, `enum csi2_compression_mode`, discard table indexing, `struct csi2_device`, and the exported lifecycle/control APIs.
- Integration role: consumed by `cfe.c` to configure CSI2 channels and receive IRQ callbacks.
- Study note: `struct csi2_device` combines media-subdevice state with hardware error accounting, so it is both a graph entity and low-level transport controller.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/dphy.c`
- Purpose: low-level control for the Synopsys D-PHY host block used by RP1 CSI-2.
- Important symbols: test-interface helpers (`set_tstclk`, `set_testen`, `set_testdin`, `dphy_transaction()`), `dphy_set_hsfreqrange()`, `dphy_init()`, `dphy_start()`, `dphy_stop()`, and `dphy_probe()`.
- Dependencies: raw MMIO plus caller-managed PM/clock context.
- Integration role: `csi2_open_rx()` and `csi2_close_rx()` delegate PHY bring-up/teardown here.
- Risks/study notes: HS frequency selection is table-driven for 80..1500 Mbps; out-of-range rates only log an error and still choose the nearest entry. The test-interface write sequence is hardware-specific and worth treating as programming protocol, not generic register poking.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/dphy.h`
- Purpose: minimal D-PHY state/API header.
- Important symbols: `struct dphy_data` and `dphy_probe/start/stop()`.
- Integration role: gives CSI2 code access to PHY rate/lane configuration and lifecycle hooks.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.c`
- Purpose: PiSP Front End subdevice and hardware submission layer. It validates FE configs, selectively writes dirty config blocks, manages FE start/stop, and exposes FE pads/formats to the media graph.
- Important symbols: FE register definitions, `pisp_fe_config_map[]` mapping dirty flags to struct offsets, `pisp_fe_validate_config()`, `pisp_fe_submit_job()`, `pisp_fe_start()`, `pisp_fe_stop()`, `pisp_fe_isr()`, and subdev pad ops/state init.
- Dependencies: Raspberry Pi FE config/statistics UAPI, shared CFE format helpers, runtime PM via callers, debugfs, and vb2 DMA-contig for output/stats buffer addresses.
- Integration role: sits between `cfe.c` scheduling and FE hardware. `cfe.c` copies FE config buffers from userspace, validates them here, and then passes queued vb2 buffers plus config to `pisp_fe_submit_job()`.
- Risks/study notes: config writes are incremental and depend on `dirty_flags`/`dirty_flags_extra`; correctness relies on callers preserving those flags accurately across frames. `submit_job()` only `WARN_ON()` if previous config is still queued. Format propagation/scaling support is explicitly incomplete (`TODO` comments), so current pad-format behavior is conservative.

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.h`
- Purpose: shared FE header exposing pad IDs, FE device state, and FE control APIs.
- Important symbols: `enum pisp_fe_pads`, `struct pisp_fe_device`, and exported validate/submit/start/stop/init helpers.
- Integration role: lets `cfe.c` treat FE as a subordinate processing block plus subdevice.

## `sources/bpf-next/drivers/media/platform/renesas/Kconfig`
- Purpose: top-level Kconfig for Renesas media drivers, covering V4L capture/output blocks, mem2mem engines, and SDR hardware.
- Important configuration: directly defines options such as `VIDEO_RCAR_CSI2`, `VIDEO_RENESAS_FCP`, `VIDEO_RENESAS_VSP1`, and sources deeper subdirectories (`rcar-isp`, `rcar-vin`, `rzg2l-cru`, `rzv2h-ivc`).
- Integration role: build/menu aggregation only, but it shows subsystem split between platform capture drivers and mem2mem accelerators.

## `sources/bpf-next/drivers/media/platform/renesas/Makefile`
- Purpose: top-level build aggregator for Renesas media drivers.
- Important configuration: always descends into several subdirectories and conditionally builds standalone objects like `rcar-csi2.o`, `rcar_fdp1.o`, `rcar_jpu.o`, and `sh_vou.o`.
- Integration role: mirrors the Kconfig organization and reveals which drivers are single-object vs subdirectory-based.
