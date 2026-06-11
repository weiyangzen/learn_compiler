## `sources/bpf-next/drivers/media/platform/Kconfig`
- Top-level Kconfig menu for `drivers/media/platform`; gates all platform-specific media drivers behind `MEDIA_PLATFORM_DRIVERS`.
- Splits the subtree into functional buckets: `V4L_PLATFORM_DRIVERS`, `SDR_PLATFORM_DRIVERS`, `DVB_PLATFORM_DRIVERS`, and `V4L_MEM2MEM_DRIVERS`.
- Defines two non-SoC ancillary options here: `VIDEO_MEM2MEM_DEINTERLACE` and `VIDEO_MUX`, with explicit subsystem selects such as `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, `MEDIA_CONTROLLER`, `REGMAP`, `V4L2_FWNODE`.
- Integration role is mostly menu plumbing plus alphabetical inclusion of per-vendor Kconfig files via `source`.
- Study note: enable paths are layered; many downstream drivers only become visible if both the media class option and the relevant bucket option are enabled.

## `sources/bpf-next/drivers/media/platform/Makefile`
- Build manifest for the same subtree; always descends into vendor directories via `obj-y += <vendor>/`.
- Ancillary platform-independent objects are built conditionally from Kconfig: `m2m-deinterlace.o` and `video-mux.o`.
- Integration role is directory ordering and object selection only; it mirrors the alphabetical structure promised by the Kconfig file.
- Risk is organizational rather than runtime: adding a new vendor driver requires keeping Kconfig and Makefile ordering in sync.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/Kconfig`
- Declares `CONFIG_VIDEO_ALLEGRO_DVT`, the Allegro DVT encoder driver option.
- Depends on mem2mem/video support and `ARCH_ZYNQMP || COMPILE_TEST`; selects `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, and `REGMAP_MMIO`.
- Help text identifies this as the Xilinx ZynqMP VCU encoder block and names the module `allegro`.
- Integration role: exposes the driver only in environments where V4L2 M2M and ZynqMP-style MMIO/regmap support exist.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/Makefile`
- Aggregates the Allegro driver from `allegro-core.o`, `allegro-mail.o`, and the codec/NAL helpers `nal-rbsp.o`, `nal-h264.o`, `nal-hevc.o`.
- Produces module/object `allegro.o` when `CONFIG_VIDEO_ALLEGRO_DVT` is enabled.
- Integration role: shows that mailbox handling and NAL generation are in-tree driver-private components, not external libraries.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-core.c`
- Main V4L2 mem2mem encoder driver for Allegro/Xilinx VCU hardware. It covers probe/remove, runtime PM, firmware loading, MCU register control, SRAM mailbox transport, channel lifecycle, VB2/V4L2 IOCTLs, and SPS/PPS/VPS injection.
- Important state types are `struct allegro_dev` for device-global resources, `struct allegro_channel` for one encoder instance, `struct allegro_mbox` for SRAM ring mailboxes, and `struct fw_info` for firmware-layout differences.
- Firmware integration is central: `supported_firmware[]` keys off MCU/codec firmware sizes, then drives mailbox offsets, mailbox protocol version, and suballocator size. `allegro_fw_callback()` resets the MCU, copies firmwares, initializes mailboxes, allocates suballocator memory, and registers the mem2mem video device.
- Encoding path: `allegro_device_run()` pulls one dst buffer and one src buffer, pushes them to firmware with opaque handles, and later `allegro_handle_encode_frame()` finishes them after parsing firmware metadata. The driver prepends H.264/HEVC parameter sets and filler into reserved headroom (`ENCODER_STREAM_OFFSET`) in capture buffers.
- V4L2 integration is broad: queue ops, format negotiation, frame interval control, encoder start/stop commands, event subscription, and a large control set for profiles, levels, QP, bitrate mode, CPB size, GOP size, and a custom encoder-buffer control.
- Hardware dependencies are explicit: regmap-backed `regs` and `sram` resources, `xlnx,vcu-settings` syscon, `core_clk`/`mcu_clk`, threaded IRQs, runtime PM, DMA-coherent buffers, and mailbox-triggered MCU commands.
- Risks visible in this file:
  - `allegro_mcu_send_create_channel()` calls `allegro_alloc_buffer()` without checking its return value before using `blob->vaddr`.
  - `v4l2_cpb_size_to_mcu()` divides by `bitrate / 1000`; bitrate controls are created with minimum `0`, so a zero bitrate can make this unsafe.
  - `allegro_mbox_write()` advances the tail without checking free space against the head; correctness depends on firmware/protocol never overfilling the ring.
  - Firmware compatibility is inferred from firmware byte sizes, which is brittle if packaging changes without size stability.
- Study note: this driver is easiest to read in layers: MCU transport, channel/config encoding, buffer lifecycle, then V4L2 control/IOCTL surface.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.c`
- Serializes and deserializes the private MCU mailbox protocol used by `allegro-core.c`.
- `msg_type_name()` maps enum values to readable names; it falls back to a static text buffer for unknown types.
- Core responsibilities are versioned encoders/decoders:
  - `allegro_encode_config_blob()` packs `create_channel_param` into firmware-specific word layouts.
  - `allegro_encode_mail()` wraps request bodies with the mailbox header.
  - `allegro_decode_mail()` parses firmware responses into uniform C structs.
- The file encodes a major protocol split between `MCU_MSG_VERSION_2018_2` and `MCU_MSG_VERSION_2019_2`; new firmware often switches from inline blobs to DMA-addressed blobs and reorders fields.
- Integration role: this is the ABI boundary between Linux-side structs and the opaque firmware message format.
- Risks:
  - `msg_type_name()` uses a shared static buffer for unknown values, so concurrent callers can race on the formatted fallback string.
  - `allegro_decode_mail()` does not discover protocol version from the message itself; callers must pre-seed `msg->header.version` correctly.
  - Many fields are named `unknown*` or are packed with magic bit positions, so maintenance requires protocol documentation or trace comparison.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/allegro-mail.h`
- Declares the private mailbox ABI: message types, firmware versions, request/response structs, config blob struct, and encode/decode APIs.
- `struct create_channel_param` is the densest contract; it collects codec, rate control, GOP, CU/TU, filter, and LDA settings that `allegro-mail.c` later bit-packs.
- `struct mcu_msg_encode_frame_response` is especially important because `allegro-core.c` consumes its partition offsets, tile geometry, slice type, QP, and error code to finalize buffers.
- Integration role: shared contract between the driver core and mailbox codec.
- Study note: the header exposes which fields are true firmware ABI versus Linux-local policy; many enums and bit flags are firmware-specific rather than V4L2-native.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.c`
- Implements H.264 RBSP/NAL read-write helpers for SPS, PPS, and filler NAL units.
- Structure-walking functions such as `nal_h264_rbsp_sps()`, `nal_h264_rbsp_pps()`, and `nal_h264_rbsp_vui_parameters()` are dual-use: the same traversal works for encode and decode through the generic RBSP ops table.
- The writer path prepends Annex B start codes and NAL headers, then emits syntax elements with Exp-Golomb/bitfield helpers from `nal-rbsp`.
- The reader path validates start code and some header fields for SPS/filler parsing; PPS parsing is looser and largely trusts structure order after the start code.
- Integration role: `allegro-core.c` uses these helpers to synthesize parameter/filler NALs because the hardware output needs software-inserted non-VCL units.
- Risks/study notes:
  - Unsupported advanced syntax branches set `rbsp->error = -EINVAL`, so this helper targets a restricted subset rather than a general H.264 parser.
  - The code assumes Annex B framing, not length-prefixed AVC.
  - `nal_h264_read_pps()` skips the NAL header instead of validating the unit type, so malformed input checks are weaker there.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.h`
- Defines C representations for H.264 SPS/PPS/VUI/HRD syntax and inline mappers from V4L2 enums to H.264 numeric fields.
- Important helpers are `nal_h264_profile()`, `nal_h264_level()`, and the colorimetry/quantization mapping functions used by `allegro-core.c` when generating SPS.
- Integration role: shared schema between the codec-specific NAL generator/parser and the Allegro encoder driver.
- Study note: the structs mirror spec syntax quite directly, including nested unions/anonymous structs for mutually exclusive syntax branches.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.c`
- HEVC/H.265 counterpart to `nal-h264.c`; it reads/writes VPS, SPS, PPS, and filler NALs in Annex B RBSP form.
- Major walkers are `nal_hevc_rbsp_profile_tier_level()`, `nal_hevc_rbsp_vps()`, `nal_hevc_rbsp_sps()`, `nal_hevc_rbsp_pps()`, and VUI/HRD helpers.
- Integration role is again software generation/parsing of non-VCL HEVC metadata used by the Allegro encoder output path.
- The implementation intentionally rejects many optional/advanced syntax areas with `rbsp_unsupported()`, keeping the supported subset narrow.
- Risks/study notes:
  - `nal_hevc_read_pps()` parses the NAL header but does not validate the NAL unit type before decoding PPS syntax.
  - Several structures assume minimal sub-layer/HRD cases (`max_num_sub_layers_minus_1 = 0`, fixed array sizes), matching the driver’s needs rather than a full-spec parser.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-hevc.h`
- Declares HEVC syntax structs for profile-tier-level, VPS, SPS, PPS, VUI, HRD, plus inline V4L2-to-HEVC mapping helpers.
- Important helpers are `nal_hevc_profile()`, `nal_hevc_tier()`, `nal_hevc_level()`, and colorimetry mapping functions used when `allegro-core.c` builds VPS/SPS/PPS.
- Integration role: the schema/API layer shared by the HEVC RBSP codec and the Allegro encoder driver.
- Study note: array sizes and some nested fields are intentionally constrained to the subset the driver emits/parses; this is not a general-purpose HEVC metadata library.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.c`
- Generic bit/Exp-Golomb reader-writer backend used by both H.264 and HEVC helpers.
- `struct rbsp` state is initialized by `rbsp_init()`, then driven through ops tables `write` and `read`; structure walkers in codec-specific files call the generic wrappers `rbsp_bit()`, `rbsp_bits()`, `rbsp_uev()`, `rbsp_sev()`.
- Handles emulation-prevention insertion/removal implicitly using `num_consecutive_zeros`; this is the core bitstream-format logic that keeps generated NAL payloads valid.
- Integration role: codec-agnostic substrate enabling symmetric read/write traversals.
- Risks/study notes:
  - Emulation-prevention bookkeeping is subtle; any off-by-one here corrupts all higher-level NAL encoders.
  - `rbsp_trailing_bits()` always pads to byte alignment; higher layers must size buffers with some slack.

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-rbsp.h`
- Public header for the RBSP bitstream helper layer.
- `struct nal_rbsp_ops` abstracts read vs write semantics; `struct rbsp` tracks buffer pointer, size, bit position, zero-run state, active ops, and sticky error.
- Integration role: lets H.264/HEVC syntax walkers be written once and reused for both encoding and decoding.
- Study note: this pattern is the key design choice behind the compact codec-specific files.

## `sources/bpf-next/drivers/media/platform/amlogic/Kconfig`
- Vendor entry point for Amlogic platform media drivers.
- Currently only sources the `c3` and `meson-ge2d` subtrees.
- Integration role is purely menu composition; no symbols are defined here.

## `sources/bpf-next/drivers/media/platform/amlogic/Makefile`
- Build manifest for the Amlogic subtree.
- Always descends into `c3/` and `meson-ge2d/`.
- Integration role mirrors `amlogic/Kconfig`; organization-only file.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/Kconfig`
- Subtree Kconfig aggregator for Amlogic C3 media IP.
- Sources three components: `isp`, `mipi-adapter`, and `mipi-csi2`.
- Integration role: exposes the C3 camera/ISP pipeline as three separately configured blocks.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/Makefile`
- Build manifest for the C3 subtree.
- Always descends into `isp/`, `mipi-adapter/`, and `mipi-csi2/`.
- Integration role is structural; it matches the C3 Kconfig decomposition.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/Kconfig`
- Declares `CONFIG_VIDEO_C3_ISP`, the Amlogic C3 ISP pipeline driver.
- Depends on `ARCH_MESON || COMPILE_TEST`, `VIDEO_DEV`, and `OF`; selects media-controller, subdev API, contiguous/vmalloc VB2 helpers, `V4L2_FWNODE`, and `V4L2_ISP`.
- Help text positions it as a raw-image processing pipeline with memory output.
- Integration role: this is a media-controller style capture pipeline, not a mem2mem encoder.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/Makefile`
- Aggregates the ISP driver from device/core/resizer/capture/stats/params objects into `c3-isp.o`.
- `c3-isp-capture.o` is one functional slice among several pipeline components.
- Integration role: shows the ISP is split by pipeline role rather than by hardware block only.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-capture.c`
- Implements the C3 ISP capture video nodes: supported formats, hardware WRMIFX3 programming, media link validation, VB2 queue operations, video-device registration, and ISR completion.
- `cap_formats[]` is the central format table. It maps upstream media-bus codes to V4L2 capture pixel formats and to hardware register fields such as output mode, plane layout, pixel width, UV swap, and chroma subsampling factors.
- Hardware path:
  - `c3_isp_cap_wrmifx3_buff()` programs DMA base addresses, using a dummy buffer when no user buffer is queued.
  - `c3_isp_cap_wrmifx3_format()` programs size, output mode, plane count, stride, pixel depth, and chroma window registers.
  - `c3_isp_cap_start()` enables the correct WRMIF path; `c3_isp_cap_stop()` disables it.
- Queue/lifecycle path:
  - VB2 buffers are turned into DMA addresses in `c3_isp_vb2_buf_init()`, queued on `pending`, and consumed one at a time by `c3_isp_cap_cfg_buff()`.
  - `c3_isp_cap_done()` timestamps and completes the current buffer from ISR context, then immediately arms the next pending buffer or dummy buffer.
  - Streaming startup starts the media pipeline, allocates the dummy DMA buffer, resumes runtime PM, enables the capture path, and enables the upstream resizer stream.
- Media-controller integration is explicit: `c3_isp_cap_link_validate()` checks the active upstream subdev format against the capture node’s configured width/height/mbus code.
- Risks:
  - `c3_isp_cap_s_fmt_mplane()` updates the active capture format without checking whether the queue is busy; that can let users change format after buffer setup.
  - The driver completes buffers under `buff_lock`; correctness depends on surrounding VB2 locking expectations.
  - Format support is tightly coupled to register definitions and `v4l2_format_info()` semantics, so adding formats requires coordinated updates across software and hardware fields.
- Study note: this file is the sink end of a media pipeline; it assumes resizer/core blocks already establish the source format and merely validates and drains it to memory.

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-common.h`
- Shared type and constant header for the C3 ISP driver family.
- Defines pipeline topology enums for core pads, resizers, capture devices, and plane indices, plus image bounds and DMA alignment constants.
- Key shared structs:
  - `c3_isp_device` is the top-level device object with clocks, media/v4l2 state, subdevices, and video nodes.
  - `c3_isp_core`, `c3_isp_resizer`, `c3_isp_capture`, `c3_isp_stats`, and `c3_isp_params` model each pipeline block/node.
  - Buffer wrapper structs (`c3_isp_cap_buffer`, `c3_isp_stats_buffer`, `c3_isp_params_buffer`, `c3_isp_dummy_buffer`) bind VB2 state to DMA or scratch state.
- Integration role: provides the shared in-memory contract across `c3-isp-*.c` files.
- Study note: the header makes the driver architecture clear: one platform device owns a media graph with subdev nodes plus three capture outputs, one stats node, and one params node.
