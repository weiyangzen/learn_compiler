## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-v4l2.c`
- Purpose: primary V4L2 userspace bridge for `pvrusb2`, exposing video/radio device nodes, file operations, read/poll streaming, and a broad ioctl surface for tuner/input/format/crop/control handling.
- Important symbols: `struct pvr2_v4l2_dev` wraps `video_device`; `struct pvr2_v4l2_fh` tracks per-open channel, stream reader, input map, waitqueue; `pvr2_ioctl_ops` binds V4L2 ioctls; `pvr2_v4l2_open/release/read/poll` implement lifetime and streaming; `pvr2_v4l2_create()` allocates/registers video and optional radio nodes; module params `video_nr`, `radio_nr`, `vbi_nr` control minor assignment.
- Dependencies: heavily depends on internal control/hardware APIs from `pvrusb2-hdw*`, `pvrusb2-context.h`, `pvrusb2-ioread.h`, plus V4L2 core (`v4l2_fh`, `video_register_device`, `video_ioctl2`).
- Integration role: translates generic V4L2 semantics into pvrusb2 control IDs (`PVR2_CID_*`), manages stream claiming and `pvr2_hdw_set_streaming()`, and tears down safely on disconnect via `check_func` / `pvr2_v4l2_internal_check()`.
- Risks: many setters ignore intermediate `pvr2_ctrl_set_value()` failures until commit; `pvr2_v4l2_internal_check()` dereferences `vp->dev_video` unconditionally; `read()` has split behavior for firmware mode vs MPEG stream mode; VBI format table exists but this file only registers video/radio here.
- Study notes: follow `pvr2_channel` ownership carefully; most ioctls are thin wrappers over control objects, so true hardware semantics live elsewhere.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-v4l2.h`
- Purpose: minimal public declaration for the V4L2 frontend object.
- Important symbols: forward declaration `struct pvr2_v4l2`; constructor `pvr2_v4l2_create(struct pvr2_context *)`.
- Dependencies: only includes `pvrusb2-context.h`.
- Integration role: lets higher-level pvrusb2 code instantiate the V4L2 bridge without exposing internals.
- Risks/study notes: no destroy API is exported; destruction is internal/disconnect-driven in the `.c` file.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.c`
- Purpose: chip-level routing adapter for the SAA7115 video decoder subdevice.
- Important symbols: `routing_scheme{0,1}` map pvrusb2 logical inputs to `SAA7115_*` routes; `pvr2_saa7115_subdev_update()` selects the route when `input_dirty` or `force_dirty` is set.
- Dependencies: `pvrusb2-hdw-internal.h`, `media/i2c/saa7115.h`, and subdev `sd->ops->video->s_routing`.
- Integration role: internal glue between pvrusb2 input state and the external decoder’s V4L2 subdevice API.
- Risks: direct call through `sd->ops->video->s_routing` assumes those ops exist; invalid routing scheme/input only logs and returns.
- Study notes: behavior varies by `hdw_desc->signal_routing_scheme`, so board descriptor contents are critical.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-video-v4l.h`
- Purpose: internal header for SAA7115 routing integration.
- Important symbols: declaration of `pvr2_saa7115_subdev_update()`.
- Dependencies: includes `pvrusb2-hdw-internal.h`.
- Integration role: exposes the chip-update hook to the rest of the pvrusb2 hardware layer.
- Risks/study notes: intentionally internal; comments make clear higher layers should use `pvrusb2-hdw.h` instead.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.c`
- Purpose: chip-level routing adapter for the WM8775 audio ADC subdevice.
- Important symbols: `pvr2_wm8775_subdev_update()` maps `PVR2_CVAL_INPUT_RADIO` to route `1`, all other inputs to route `2`, then calls `sd->ops->audio->s_routing`.
- Dependencies: `pvrusb2-hdw-internal.h`, V4L2 subdev audio ops.
- Integration role: keeps external audio input routing synchronized with pvrusb2’s current logical input.
- Risks: same unchecked function-pointer assumption as the SAA7115 path.
- Study notes: audio routing policy is intentionally simple: radio gets a dedicated source, everything else shares one input.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-wm8775.h`
- Purpose: internal declaration for the WM8775 update hook.
- Important symbols: `pvr2_wm8775_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *)`.
- Dependencies: `pvrusb2-hdw-internal.h`.
- Integration role: lets the hardware layer call into the WM8775-specific adapter.
- Risks/study notes: no public ABI surface beyond the single helper.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2.h`
- Purpose: shared pvrusb2 driver constant definition.
- Important symbols: `#define PVR_NUM 20`.
- Integration role: bounds per-unit module parameter arrays such as `video_nr[]` and `radio_nr[]`.
- Risks/study notes: comment notes extra devices still work but lose indexed parameter support if the cap is too small.

## `sources/bpf-next/drivers/media/usb/pwc/Kconfig`
- Purpose: build-time configuration for the `pwc` USB webcam driver.
- Important symbols/config: `CONFIG_USB_PWC` enables the module and selects `VIDEOBUF2_VMALLOC`; `CONFIG_USB_PWC_DEBUG` gates verbose tracing; `CONFIG_USB_PWC_INPUT_EVDEV` enables snapshot-button input events and defaults to `y`.
- Dependencies: requires `VIDEO_DEV`; input-event option also depends on `INPUT`.
- Integration role: controls whether the driver, debug paths, and button input support are compiled.
- Risks/study notes: help text explicitly excludes unsupported camera variants and points newer Logitech devices to UVC instead.

## `sources/bpf-next/drivers/media/usb/pwc/Makefile`
- Purpose: object composition for the `pwc` module.
- Important symbols/config: `pwc-objs` includes transport (`pwc-if.o`), controls (`pwc-ctrl.o`, `pwc-v4l.o`), decompression (`pwc-uncompress.o`, `pwc-dec1.o`, `pwc-dec23.o`), and large mode/ROM tables (`pwc-kiara.o`, `pwc-timon.o`); `obj-$(CONFIG_USB_PWC) += pwc.o`.
- Integration role: shows the driver is linked as one monolithic module, with codec tables compiled in.
- Study notes: no conditional compilation split for decompressor objects here; all codec support is built whenever `USB_PWC` is enabled.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-ctrl.c`
- Purpose: low-level USB control-message layer plus video-mode selection for Nala/Timon/Kiara camera families.
- Important symbols: `recv_control_msg()`, `send_control_msg()`, `send_video_command()` wrap vendor USB requests; `set_video_mode_{Nala,Timon,Kiara}()` choose table entries and populate `pdev` state; `pwc_set_video_mode()` is the shared frontend; `pwc_get_fps*()` enumerate supported frame rates; helpers get/set 8/16-bit controls and power/LED state.
- Dependencies: USB core, codec tables from `pwc-nala.h`, `pwc-timon.h`, `pwc-kiara.h`, decompressor init hooks `pwc_dec1_init()` / `pwc_dec23_init()`, and many request/formatter macros from unseen `pwc.h`.
- Integration role: central hardware programming layer used by probe, control handling, and stream startup.
- Risks: table-driven mode selection is sensitive to correct bounds and camera family classification; some error handling only logs; Nala frame-rate mapping is coarse and clamps unsupported requests.
- Study notes: the `mode[]` blobs are ABI-relevant camera command payloads; `frame_size`, `vbandlength`, `valternate`, and `pixfmt` are derived here and consumed widely elsewhere.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec1.c`
- Purpose: minimal initializer for codec1 decompression state.
- Important symbols: `pwc_dec1_init()` only copies `pdev->release` into `pdev->dec1.version`.
- Dependencies: `struct pwc_device`/`struct pwc_dec1_private` from headers.
- Integration role: placeholder setup invoked when compressed Nala streams are selected.
- Risks: no actual decompression implementation exists here; this aligns with `pwc-uncompress.c` later returning `-ENXIO` for codec1 compressed streams.
- Study notes: codec1 support is structurally present but functionally incomplete in this subset.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec1.h`
- Purpose: header for codec1 decompression state.
- Important symbols: `struct pwc_dec1_private { int version; }`; `pwc_dec1_init()`.
- Integration role: embeds per-device codec1 state in `struct pwc_device`.
- Study notes: very small state footprint reflects missing decompressor body.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.c`
- Purpose: full software decompressor for codec2/codec3 compressed webcam frames into planar YUV420.
- Important symbols: table builders (`build_subblock_pattern`, `build_bit_powermask_table`, `build_table_color`, `fill_table_dc00_d800`), init `pwc_dec23_init()`, bitstream macros, block decoder `decode_block()`, band decoder `DecompressBand23()`, and public `pwc_dec23_decompress()`.
- Dependencies: ROM tables from `pwc-timon.h` and `pwc-kiara.h`, mutexes, slab/string helpers; state layout in `pwc_dec23_private`.
- Integration role: consumes camera command byte `cmd[2]` to derive coding mode, precomputes decode tables, then converts compressed payload bands into the buffer exposed to V4L2.
- Risks: performance-sensitive and difficult to audit; many static lookup tables and custom bitstream operations increase correctness risk; pointer arithmetic on raw stream data assumes trusted frame layout and dimensions.
- Study notes: `cmd[2]` is effectively part of the compressed-stream ABI; `last_cmd_valid/last_cmd` avoids expensive table rebuilds when the mode is unchanged.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.h`
- Purpose: state definition and API for codec2/3 decompression.
- Important symbols: `struct pwc_dec23_private` contains mutex, cached mode byte, bit reservoir state, temporary 4x4 block storage, decode tables, and precomputed color/subblock tables; exported `pwc_dec23_init()` and `pwc_dec23_decompress()`.
- Integration role: provides the persistent per-device workspace needed by `pwc-dec23.c`.
- Risks/study notes: state object is large; repeated per-device allocation inside `struct pwc_device` matters for memory footprint.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-if.c`
- Purpose: USB transport, probe/disconnect handling, vb2 queue operations, isochronous URB streaming, and top-level video-device registration for `pwc`.
- Important symbols: `pwc_device_table` and `pwc_driver`; URB helpers `pwc_alloc_urb_buffer()` / `pwc_free_urb_buffer()`; frame assembler `pwc_isoc_handler()`; stream lifecycle `pwc_isoc_init()` / `pwc_isoc_cleanup()`; vb2 ops `queue_setup`, `buffer_*`, `start_streaming`, `stop_streaming`; USB entry points `usb_pwc_probe()` and `usb_pwc_disconnect()`.
- Dependencies: USB core, DMA mapping, vb2/v4l2 core, control layer (`pwc_set_video_mode`, `pwc_init_controls`, `pwc_camera_power`, `pwc_set_leds`), decompression frontend, optional input subsystem.
- Integration role: this is the driver backbone: detects supported hardware, allocates `struct pwc_device`, sets formats/controls, registers V4L2, gathers isochronous payloads into frame buffers, and handles disconnect.
- Risks: large probe switch is tableless and easy to drift; `usb_pwc_probe()` in this subset never calls `usb_set_intfdata()`, while disconnect expects `usb_get_intfdata(intf)`, which is a notable lifetime/integration concern unless done elsewhere off-screen; URB callback error recovery is best-effort and drops frames after repeated faults.
- Study notes: streaming path assembles raw frame payloads first, then decompression happens later in `buffer_finish`; compressed/uncompressed frame format assumptions flow from `pwc_set_video_mode()`.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.c`
- Purpose: static mode tables and ROM decode tables for Kiara-family (codec3) webcams.
- Important symbols: `Kiara_fps_vector`, `Kiara_table[PSZ_MAX][6][4]`, and massive `KiaraRomTable[8][2][16][8]`.
- Dependencies: declarations from `pwc-kiara.h`.
- Integration role: `pwc-ctrl.c` uses `Kiara_table` to pick USB alternate settings and command payloads; `pwc-dec23.c` uses `KiaraRomTable` to build decompression lookup tables.
- Risks: these arrays are effectively firmware protocol data; corruption or mismatch would break mode programming or decompression with little type safety.
- Study notes: most entries are static data, not logic; understanding the driver often means tracing how these blobs are consumed rather than reading the table contents.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.h`
- Purpose: declarations for Kiara mode/ROM tables.
- Important symbols: `PWC_FPS_MAX_KIARA`, `struct Kiara_table_entry`, externs for `Kiara_table`, `KiaraRomTable`, `Kiara_fps_vector`.
- Dependencies: `pwc.h`.
- Integration role: shared contract between control-mode selection and decompression code.
- Study notes: `mode[12]`, `alternate`, `packetsize`, and `bandlength` are the essential hardware-programming fields.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-misc.c`
- Purpose: misc shared data and camera-family construction helpers.
- Important symbols: `pwc_image_sizes`, `pwc_get_size()` chooses the largest supported mode fitting a request, `pwc_construct()` sets `image_mask`, control interface, endpoint, and frame header/trailer sizes by codec family.
- Dependencies: `pwc.h` macros like `DEVICE_USE_CODEC1/3`, `PSZ_*`, `TOUCAM_*`.
- Integration role: foundational parameter setup used during probe and format negotiation.
- Risks: `pwc_get_size()` silently falls back to smallest supported mode if nothing fits; that behavior affects `TRY_FMT`/`S_FMT`.
- Study notes: `image_mask` is the authoritative per-family resolution capability bitmap within this subset.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-nala.h`
- Purpose: inline static initializer data for Nala-family mode table, included directly into `pwc-ctrl.c`.
- Important symbols: per-resolution/per-fps `Nala_table_entry` initializer values with `alternate`, `compressed`, and 3-byte `mode`.
- Integration role: supplies the only Nala mode-selection data used by `set_video_mode_Nala()`.
- Risks: include-file style hides ownership and can be missed by tooling; compressed Nala modes exist here even though the decompressor path is not implemented later.
- Study notes: this file is data-only but ABI-relevant because the `mode` bytes are sent directly to hardware.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-timon.c`
- Purpose: static mode tables and ROM decode tables for Timon-family (codec2) webcams.
- Important symbols: `Timon_fps_vector`, `Timon_table[PSZ_MAX][PWC_FPS_MAX_TIMON][4]`, `TimonRomTable[16][2][16][8]`.
- Dependencies: `pwc-timon.h`.
- Integration role: parallels Kiara support: control layer uses `Timon_table`, decompressor uses `TimonRomTable`.
- Risks/study notes: same table-integrity concerns as Kiara; the large static ROM data is central to codec2 decompression correctness.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-timon.h`
- Purpose: declarations for Timon mode/ROM tables.
- Important symbols: `PWC_FPS_MAX_TIMON`, `struct Timon_table_entry`, externs for `Timon_table`, `TimonRomTable`, `Timon_fps_vector`.
- Dependencies: `pwc.h`.
- Integration role: shared interface for codec2 mode selection and decompression setup.
- Study notes: `mode[13]` is one byte longer than Kiara’s command payload, matching the separate control logic in `pwc-ctrl.c`.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-uncompress.c`
- Purpose: decompression frontend called after frame capture completes, converting stored raw/compressed frame data into the buffer returned to userspace.
- Important symbols: `pwc_decompress()` handles three cases: raw passthrough (`V4L2_PIX_FMT_PWC1/PWC2`), uncompressed YUV byte shuffling (`vbandlength == 0`), and compressed codec2/3 decompression via `pwc_dec23_decompress()`.
- Dependencies: vb2 buffer helpers, codec init/output state from `pwc.h`, `pwc-dec1.h`, `pwc-dec23.h`.
- Integration role: bridge between transport-layer frame assembly in `pwc-if.c` and userspace-visible pixel buffers.
- Risks: codec1 compressed streams explicitly fail with `-ENXIO`; uncompressed conversion relies on exact packed source layout and uses typed pointer casting heavily.
- Study notes: payload sizing is set here with `vb2_set_plane_payload()`, so userspace-visible buffer lengths are finalized at decompression time.

## `sources/bpf-next/drivers/media/usb/pwc/pwc-v4l.c`
- Purpose: V4L2 ioctl/control implementation for `pwc`, including custom controls, format negotiation, frame size/rate enumeration, and stream parameter handling.
- Important symbols: control definitions/configs for white balance, contour, backlight, flicker, noise reduction, user/factory restore, motor pan/tilt; `pwc_init_controls()` populates the handler from live camera defaults; `pwc_g_volatile_ctrl()` refreshes cached auto values; `pwc_s_ctrl()` translates control writes into USB messages; `pwc_vidioc_try_fmt()`/`pwc_s_fmt_vid_cap()`/`pwc_s_parm()` drive mode selection; `pwc_ioctl_ops` is the exported ioctl table.
- Dependencies: V4L2 control core, low-level USB control helpers from `pwc-ctrl.c`, mode sizing from `pwc-misc.c`, many request/formatter macros from unseen `pwc.h`.
- Integration role: this is the main userspace control plane layered above the USB command backend and below `video_ioctl2`.
- Risks: control semantics vary significantly by codec family; several “GET_* is unreliable” comments indicate hardware quirks; raw pixel formats are family-dependent and partially constrained in `TRY_FMT`.
- Study notes: caching fields like `last_*_update` and `*_valid` are important for volatile controls; custom IDs use `V4L2_CID_USER_BASE | 0xf000` offseting, so ABI stability depends on that mapping remaining unchanged.
