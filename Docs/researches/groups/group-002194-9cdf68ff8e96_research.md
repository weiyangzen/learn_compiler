## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-m2m.c`
Purpose: V4L2 mem2mem front-end for i.MX8 ISI, exposing format negotiation, buffer queues, controls, suspend/resume, and media registration for memory-to-memory scaling/format conversion.

Important symbols/configuration: `mxc_isi_m2m_ctx` holds per-filehandle queue formats, control state, `vb2_lock`, and `chained` status; `mxc_isi_m2m_device_run()` reconfigures the channel on context switches and programs source/destination DMA addresses; `mxc_isi_m2m_vb2_prepare_streaming()` manages runtime PM, pipe acquisition, usage counting, and channel chaining when width exceeds `MXC_ISI_MAX_WIDTH_UNCHAINED`; `mxc_isi_m2m_s_fmt_vid()` propagates output format changes to capture, and capture is downscale-only in `__mxc_isi_m2m_try_fmt_vid()`.

Dependencies/integration: Built on V4L2 mem2mem, vb2 DMA-contig, runtime PM, media controller, and `imx8-isi-core.h` channel helpers such as `mxc_isi_channel_config()`, `*_set_input_format()`, `*_chain()`, `*_release()`. Shares pipe 0 and global `m2m->lock/usage_count/chained_count` across contexts.

Risks: Format setting is asymmetric because output changes always overwrite capture state; correctness depends on strict pairing of `prepare_streaming()`/`unprepare_streaming()` usage counts; `WARN_ON(m2m->usage_count < 0)` shows underflow is a concern; suspend/resume restores only coarse state and forces `last_ctx = NULL`, so reconfiguration timing matters.

Study notes: Read this together with `imx8-isi-video.c` for shared queue/buffer helpers and with the register/header/core code to map `alpha`, flips, chaining, and DMA plane layout to hardware programming.

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-pipe.c`
Purpose: ISI pipeline subdevice for capture path media-bus negotiation, crop/compose handling, channel enable/disable, IRQ dispatch, and pipe resource lifecycle.

Important symbols/configuration: `mxc_isi_bus_formats[]` maps sink/source media-bus codes to internal encoding classes (`YUV`, `RGB`, `RAW`); `mxc_isi_pipe_enable()` resolves the active crossbar input, reads sink/source/crop/compose state, and calls `mxc_isi_channel_config()` plus `v4l2_subdev_enable_streams()` on the crossbar; `mxc_isi_pipe_set_fmt()` clamps sink width based on whether an adjacent channel exists for chaining and propagates format/crop/compose between pads; `mxc_isi_pipe_set_selection()` enforces source-only crop and sink-only compose.

Dependencies/integration: Depends on crossbar routing state, `imx8-isi-regs.h` IRQ bits, and core channel helpers. It is the bridge between upstream subdev routing and downstream capture video node configuration.

Risks: Multiple state propagations are implicit; sink/source format, crop, and compose must stay coherent or `mxc_isi_pipe_enable()` will program mismatched geometry. IRQ handler only logs overflow/write errors and delegates frame-complete handling via `pipe->irq_handler`, so recovery policy lives elsewhere.

Study notes: The bus format table is the key compatibility contract: RAW must preserve code, while RGB/YUV may convert to fixed 24-bit source codes.

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-regs.h`
Purpose: Register and bitfield definitions for the i.MX8 ISI channel block.

Important symbols/configuration: Defines channel control, image format selection, crop/scale registers, CSC coefficients, ROI alpha windows, input/output buffer addresses, pitch fields, interrupt/status bits, and extended address registers. Key enums include `CHNL_IMG_CTRL_FORMAT_*`, `CHNL_MEM_RD_CTRL_IMG_TYPE_*`, `CHNL_STS_*`, and chaining/source-selection fields in `CHNL_CTRL`.

Dependencies/integration: Consumed by ISI core/pipeline/video logic for MMIO programming. Encodes the ABI between driver logic and hardware.

Risks: Many fields are raw shift/mask macros with no type safety; several names imply subtle hardware semantics (`RAW10` vs `RAW16`, panic/overflow thresholds, chaining modes). Misuse would silently program wrong formats or buffer layouts.

Study notes: This header is best read beside `imx8-isi-video.c` format tables and channel helper implementations to connect V4L2 formats to `CHNL_IMG_CTRL`/`CHNL_MEM_RD_CTRL` values.

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-video.c`
Purpose: Capture video node for an ISI pipe, including format tables, vb2 queueing, discard-buffer based ping-pong output handling, controls, ioctls, suspend/resume, and registration.

Important symbols/configuration: `mxc_isi_formats[]` maps media-bus codes and V4L2 fourccs to ISI input/output format selectors, plane counts, subsampling, and encoding; `mxc_isi_format_try()` clamps geometry, normalizes colorspace metadata, computes bytesperline/sizeimage, and handles packed multi-color-plane single-memory-plane layouts; `mxc_isi_video_frame_write_done()` implements the two-buffer hardware ping-pong model plus race handling and fallback discard buffers; `mxc_isi_vb2_prepare_streaming()` acquires the media pipeline and validates that the pipe source format matches the video format before allocating discard buffers.

Dependencies/integration: Uses the pipe subdev as authoritative source-format state, core channel helpers for programming output format/alpha/flip, vb2 DMA-contig for capture buffers, and media pipeline helpers for graph start/stop.

Risks: The frame-completion path is concurrency-heavy and explicitly handles lost/raced frame-end interrupts by skipping completion and adjusting `frame_count`; buffer ordering depends on active/pending/discard list discipline. Format validation is strict and can reject user-configured capture settings if subdev and video node drift.

Study notes: This file contains the most detailed behavioral commentary in the subset; the ping-pong/discard-buffer explanation is the key to understanding runtime buffer ownership.

## `sources/bpf-next/drivers/media/platform/nxp/imx8mq-mipi-csi2.c`
Purpose: V4L2 subdevice driver for the i.MX8MQ/i.MX8QXP/i.MX8ULP MIPI CSI-2 receiver, covering PHY/GPR programming, format passthrough, async sensor binding, runtime/system PM, and optional interconnect bandwidth control.

Important symbols/configuration: `struct csi_state` stores MMIO, clocks, reset/regulator, notifier, lane config, and PM state bits; `imx8mq_data` and `imx8qxp_data` select SoC-specific PHY enable/disable sequences; `imx8mq_mipi_csi_calc_hs_settle()` derives `hs_settle` from sensor link frequency and escape clock period; `imx8mq_mipi_csi_s_stream()` brackets stream start/stop with runtime PM and source-subdev `s_stream`; `imx8mq_mipi_csi_async_register()` parses endpoint data lanes and binds the remote source subdev.

Dependencies/integration: Talks to upstream sensor subdev through async notifier and media links, uses reset/clk/regmap/regulator/ICC subsystems, and exposes a simple sink/source format propagation model with no transcoding.

Risks: `hs_settle` depends on correct `link_freq` reporting and exact lane mapping; only monotonic lane numbering is accepted. PM state uses manual bit flags (`ST_POWERED`, `ST_STREAMING`, `ST_SUSPENDED`), so ordering bugs could produce mismatched software/hardware state. The source format is always mirrored from sink, so any downstream expectation of conversion is invalid.

Study notes: Separate the generic receiver CSR programming (`CSI2RX_*`) from SoC-specific PHY/GPR enable paths; that split explains why `plat_data` has `enable/disable/use_reg_csr`.

## `sources/bpf-next/drivers/media/platform/nxp/mx2_emmaprp.c`
Purpose: Older mx2 eMMa-PrP mem2mem V4L2 driver that converts/scales YUYV input to YUV420 output using direct register programming and a simple V4L2 mem2mem queue model.

Important symbols/configuration: Register block macros for `PRP_*`; only two formats are supported in `formats[]` (`V4L2_PIX_FMT_YUYV` output queue, `V4L2_PIX_FMT_YUV420` capture queue); `emmaprp_device_run()` programs source/destination addresses and enables channel 2 output; `emmaprp_irq()` handles completion and bus errors; `vidioc_try_fmt()` bounds dimensions with alignment rules and computes bytesperline/sizeimage.

Dependencies/integration: Uses V4L2 mem2mem, vb2 DMA-contig, platform clocks, IRQ, and a single `video_device`. No media-controller graph integration.

Risks: Very narrow format support; no explicit start/stop vb2 streaming ops, so lifecycle is comparatively minimal. Clock enable/disable is tied to file open/release, not per-stream. Error handling resets hardware on bus errors but still finishes the job, so corruption is possible. `MODULE_AUTHOR` string is malformed in the visible source.

Study notes: This is a legacy-style mem2mem driver compared with the richer i.MX8 ISI implementation; useful as a contrast for minimal mem2mem plumbing.

## `sources/bpf-next/drivers/media/platform/qcom/Kconfig`
Purpose: Top-level Qualcomm media platform Kconfig aggregator.

Important symbols/configuration: Only three `source` lines include `camss`, `iris`, and `venus` subdirectories.

Dependencies/integration: This is the menu entry point under `drivers/media/platform/qcom`.

Risks: None in logic; changes here affect build visibility only.

Study notes: The file exists mainly to wire subsystem-local Kconfigs into the media build.

## `sources/bpf-next/drivers/media/platform/qcom/Makefile`
Purpose: Top-level Qualcomm media platform Makefile.

Important symbols/configuration: Unconditionally descends into `camss/`, `iris/`, and `venus/` via `obj-y`.

Dependencies/integration: Delegates feature gating to child Makefiles/Kconfig rather than this file.

Risks: None beyond build inclusion behavior.

Study notes: Simple dispatcher; real object selection happens below.

## `sources/bpf-next/drivers/media/platform/qcom/camss/Kconfig`
Purpose: Build option for the Qualcomm CAMSS driver.

Important symbols/configuration: `VIDEO_QCOM_CAMSS` is tristate, depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `(ARCH_QCOM && IOMMU_DMA) || COMPILE_TEST`, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_SG`, and `V4L2_FWNODE`.

Dependencies/integration: Encodes core subsystem requirements for the camera graph and scatter-gather vb2 backend.

Risks: `COMPILE_TEST` allows non-QCOM builds, so code must remain portable at compile time.

Study notes: The selects explain why the driver stack assumes MC/subdev APIs and SG-backed video buffers.

## `sources/bpf-next/drivers/media/platform/qcom/camss/Makefile`
Purpose: Object list for building `qcom-camss.o`.

Important symbols/configuration: Aggregates core CAMSS pieces, multiple CSID/CSIPHY/VFE generation files, video, and format helpers; gated by `CONFIG_VIDEO_QCOM_CAMSS`.

Dependencies/integration: Shows the driver is organized by hardware block plus per-generation specializations.

Risks: Build-time composition is dense; adding a new IP revision requires both resource wiring and Makefile inclusion.

Study notes: This file is the quickest map of CAMSS module boundaries and supported hardware revisions.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-340.c`
Purpose: Hardware-ops implementation for Qualcomm CSID revision 340.

Important symbols/configuration: Defines register offsets for reset, IRQ, CSI2 RX config, and per-RDI configuration; `__csid_configure_rx()` programs active lanes, lane mapping, and PHY index; `__csid_configure_rdi_stream()` derives internal CID fields from VC/DT and programs RDI as NOP decode for raw dump; `csid_reset()` waits on `reset_complete` after asserting reset strobes; `csid_ops_340` publishes the revision-specific callbacks.

Dependencies/integration: Plugs into generic `camss-csid.c` through `struct csid_hw_ops`; uses `csid_get_fmt_entry()` and common `csid_device` state.

Risks: `CSID_RDI_CFG0_VC_MASK` is only `GENMASK(23, 22)` here while comments describe a wider VC field; the visible code assumes 4 VCs anyway. No test generator support.

Study notes: This is a compact gen2-style implementation with multi-VC support through multiple RDI ports, but without the heavier wrapper/buf-done handling seen in newer revisions.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-1.c`
Purpose: CSID hardware-ops implementation for early gen1 revision 4.1.

Important symbols/configuration: `csid_configure_stream()` either configures the built-in test generator or external PHY input, then populates CID LUT and CID config for VC0/CID0; testgen programming uses blanking, line count, bytes/line, DT, and payload mode registers; `csid_reset()` writes `0x7fff` to reset command and waits for completion; `csid_subdev_init()` enables gen1 test pattern menu support.

Dependencies/integration: Uses shared `csid_device`, `csid_testgen_modes`, and format lookup helpers. Assumes a single VC/CID stream model.

Risks: Hard-coded `vc = 0` and `cid = vc * 4` mean no visible multi-VC demux support in this revision-specific file. Stream disable mainly shuts off testgen and does not obviously undo CID programming.

Study notes: Compare with 4.7 to see how later gen1 revisions add packed 10-bit output handling while retaining the same overall programming model.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-7.c`
Purpose: CSID hardware-ops for gen1 revision 4.7.

Important symbols/configuration: Largely mirrors 4.1 but with shifted register layout and extra handling for `MEDIA_BUS_FMT_*_2X8_PADHI_LE`; when sink/source code pair requests packed 10-bit output, `csid_configure_stream()` sets `RDI_MODE_PLAIN_PACKING`, `PLAIN_FORMAT_16`, and LSB alignment.

Dependencies/integration: Same generic CSID hooks as 4.1; relies on `csid_src_pad_code()` in the common layer to expose packed source alternatives.

Risks: Packed-format behavior depends on exact sink/source code combination; format mismatch could silently fall back to raw dump mode. Like 4.1, configuration is centered on VC0.

Study notes: The notable delta versus 4.1 is output packing support, not graph/control structure.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-680.c`
Purpose: CSID hardware-ops for newer Qualcomm revision 680 with wrapper IO-path configuration, buf-done interrupts, RUP/reg-update tracking, and per-RDI multi-VC operation.

Important symbols/configuration: `__csid_configure_top()` enables internal CSID to IFE routing in wrapper registers; `__csid_configure_rdi_stream()` programs per-VC RDI config, timestamps, drop/crop enables, MIPI packing, and IRQ subsampling defaults; `csid_reg_update()`/`csid_reg_update_clear()` manipulate `CSID_REG_UPDATE_CMD`; `csid_isr()` clears top/RX/RDIN/buf-done interrupts, completes reset, clears RUP state, and calls `camss_buf_done()`; `csid_ops_680` exposes `reg_update`.

Dependencies/integration: Depends on wrapper base in `camss`, parent buffer-done handling through `camss_buf_done()`, and generic CSID VC bookkeeping. This revision moves more bus-done/RUP signaling into CSID.

Risks: RDI setup enables many knobs (`DROP_*`, `CROP_*`) by default without programming explicit patterns beyond zero/one defaults; correctness depends on hardware semantics of those defaults. The file mixes lite/full offsets and wrapper routing, so resource descriptions must match hardware exactly.

Study notes: This is the best visible example of CSID acting as a multi-stream demux feeding downstream write masters, not just simple CSI decoding.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen1.h`
Purpose: Gen1 CSID decode/packing constants.

Important symbols/configuration: Enumerates `DECODE_FORMAT_*` values for uncompressed and DPCM inputs and plain-format selectors `PLAIN_FORMAT_PLAIN8`/`PLAIN_FORMAT_PLAIN16`.

Dependencies/integration: Used by gen1 CSID revision files and common format tables.

Risks: Pure macro header; misuse would manifest as wrong hardware packing/decode mode.

Study notes: Needed to interpret `decode_format` fields in `formats_4_1`/`formats_4_7` and packed-output conditionals in `camss-csid-4-7.c`.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.c`
Purpose: Shared CSID generation-2 hardware-ops implementation, including lite/non-lite offset handling and test generator support.

Important symbols/configuration: Extensive register macros abstract gen2 lite/full layouts; `__csid_configure_testgen()` programs VC, blanking, LFSR seed, frame size, data type, payload mode, and lane count; `__csid_configure_rdi_stream()` sets timestamping, decode mode `DECODE_FORMAT_PAYLOAD_ONLY`, VC/DT/DT_ID, drop/crop defaults, and enable bit; `csid_reset()` clears/arms reset-done IRQ and preserves registers by strobing reset bits; `csid_ops_gen2` exports the callbacks.

Dependencies/integration: Uses `csid_is_lite()`, generic `csid_device` format/phy/testgen state, and common testgen mode list. Serves as the baseline for other gen2-derived revisions.

Risks: The code configures only enabled VCs, so stale state on disabled channels relies on reset/previous programming. Testgen and external PHY use the same per-VC RDI path, so control-plane mistakes can affect all enabled streams.

Study notes: This file is the reference for gen2 semantics; compare 340/680 to see which pieces were specialized later.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.h`
Purpose: Gen2 CSID decode/encode/plain-format constants.

Important symbols/configuration: Adds broader `DECODE_FORMAT_*` coverage including 16/20-bit and `PAYLOAD_ONLY`, plus `ENCODE_FORMAT_RAW_*` and `PLAIN_FORMAT_PLAIN32`.

Dependencies/integration: Used by gen2/gen3/gen2-derived CSID implementations and common format tables.

Risks: Macro-only ABI header.

Study notes: `DECODE_FORMAT_PAYLOAD_ONLY` is especially important because several RDI implementations use it instead of sensor-specific decode formats for raw dump paths.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.c`
Purpose: CSID hardware-ops for generation 3 Qualcomm blocks, including 690-specific lite/full offsets, wrapper routing, RUP/AUP command handling, and CSID-originated buf-done notifications.

Important symbols/configuration: `__csid_configure_wrapper()` enables internal CSID to IFE unless the block is lite; `__csid_configure_rdi_stream()` programs timestamping, payload-only decode, DT/VC mapping, MIPI packing, and IRQ subsample defaults; `csid_subdev_reg_update()` manipulates `CSID_RUP_AUP_CMD`; `csid_isr()` clears top/RX/RDIN/buf-done interrupts, clears reg-update on `RUP_DONE_IRQ_STATUS`, and signals `camss_buf_done()`; `csid_reset()` masks top and per-RDI buf-done interrupts before reset.

Dependencies/integration: Depends on `camss->res->version` for 690-specific offset logic and on generic CSID VC state. Test generator hook exists but is effectively disabled (`return 0`, `nmodes = DISABLED`).

Risks: Offset macros are conditional on both lite/full and SoC version, making address correctness resource-sensitive. `__csid_configure_rdi_stream()` only sets enable, never clears it on disable in the visible code path except by rewriting base config before conditional OR, so disable semantics depend on rewritten zeroed config.

Study notes: Gen3 shifts more synchronization responsibility into CSID itself, especially for RUP and buf-done signaling toward downstream blocks.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.h`
Purpose: Gen3 CSID decode/plain-format constants.

Important symbols/configuration: Defines uncompressed 8/10/12/14/16/20/24-bit decode values and `DECODE_FORMAT_PAYLOAD_ONLY`, plus plain 8/16/32 selectors.

Dependencies/integration: Used by gen3 CSID implementations and shared format tables when programming RDI decode modes.

Risks: None beyond macro misuse.

Study notes: Smaller than gen2 because the visible gen3 code does not expose encode-format/testgen-specific constants here.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.c`
Purpose: Common CSID subdevice layer: format tables, clock-rate selection, power/stream control, pad format negotiation, test-pattern control, resource initialization, link setup, and entity registration.

Important symbols/configuration: `formats_4_1`, `formats_4_7`, `formats_gen2` map media-bus codes to CSI-2 DT/decode/bpp/spp metadata; `csid_set_clock_rates()` derives CSI clock requirements from sink format and lane count; `csid_set_power()` sequences parent device get/put, runtime PM, regulators, clocks, IRQ enable, reset, and version read; `csid_set_stream()` triggers revision-specific `configure_stream()` when VC state changed; `csid_try_format()`/`csid_set_format()` keep sink and source pads synchronized except when testgen drives source independently; `csid_link_setup()` updates `phy.csiphy_id`, lane count/assignment, and enabled VC bitmask from media links.

Dependencies/integration: Central glue between V4L2 subdev core/pad ops, CAMSS resource tables, CSIPHY link state, revision-specific `csid_hw_ops`, clocks/regulators/PM, and media-controller graph setup.

Risks: `phy.need_vc_update` gates hardware reprogramming, so link/format changes must correctly toggle it. Source pad handling for multiple VCs is inferred from pad index minus one, making pad numbering part of the ABI. Clock-rate selection depends on sensor-reported link frequency and may choose highest rate when unavailable.

Study notes: This is the architectural hub for all CSID revisions; the per-revision files mostly fill in `hw_ops` register programming under this shared lifecycle.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid.h`
Purpose: Public internal header for the CAMSS CSID block.

Important symbols/configuration: Defines pad numbering (`MSM_CSID_PAD_SINK`, first source pad, `MSM_CSID_MAX_SRC_STREAMS`), reset timeout, testgen mode enum, `csid_format_info`, `csid_testgen_config`, `csid_phy_config`, `csid_hw_ops`, `csid_subdev_resources`, and `csid_device`. Declares helpers for format lookup, registration, ID lookup, lite detection, HW version, and src-pad code resolution.

Dependencies/integration: Shared by common CSID code and all revision-specific implementations; it is the main contract between CAMSS resource descriptions and hardware ops.

Risks: `csid_hw_ops` has optional members like `reg_update`; callers must respect revision capabilities. `csid_device` stores both active formats and runtime state, so ordering assumptions in common/revision code matter.

Study notes: Read this first when tracing CSID code; it explains the layering and what each revision file is allowed to specialize.

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csiphy-2ph-1-0.c`
Purpose: Hardware-ops implementation for Qualcomm 2-phase CSIPHY v1.0, handling reset, settle timing, lane enable/disable, and IRQ clearing.

Important symbols/configuration: `csiphy_get_lane_mask()` includes clock lane plus active data lanes; `csiphy_settle_cnt_calc()` derives HS settle counter from MIPI link frequency and timer clock; `csiphy_lanes_enable()` programs init/wakeup timing, power config, combo mode reset state, per-lane settle count, and interrupt masks/clears; `csiphy_isr()` clears per-lane interrupt status and toggles global IRQ command.

Dependencies/integration: Consumed through `struct csiphy_hw_ops` from the CAMSS CSIPHY common layer; relies on `csiphy_config` lane map and externally computed/available `timer_clk_rate`.

Risks: If link frequency is unavailable, settle count becomes 0 and hardware runs with default/minimal timing. Lane programming iterates data lanes plus clock lane and assumes valid `lane_cfg->data[i].pos` numbering.

Study notes: This file is focused purely on PHY electrical/low-level timing setup; media graph and format concerns live in CSID/common layers above it.
