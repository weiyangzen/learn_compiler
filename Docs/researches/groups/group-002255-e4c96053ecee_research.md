## `sources/bpf-next/drivers/media/usb/go7007/go7007-fw.c`
- Purpose: builds the encoder firmware image at runtime by mixing a binary template (`go7007/go7007tv.bin`) with dynamically generated codec headers, bitrate-control tables, config register packages, A/V sync data, audio setup, and motion-detection maps.
- Important symbols: `FLAG_MODE_*` and `FLAG_SPECIAL` drive template chunk selection; `SPECIAL_*` dispatches dynamic chunk generation in `do_special()`. `struct code_gen` plus `CODE_ADD`/`CODE_LENGTH` implement bit-level MPEG header emission.
- Codec/header generation: `mjpeg_frame_header()`, `mpeg1_frame_header()`, `mpeg1_sequence_header()`, `mpeg4_frame_header()`, and `mpeg4_sequence_header()` synthesize headers from `struct go7007` fields such as `format`, `width`, `height`, `sensor_framerate`, `fps_scale`, `aspect_ratio`, `ipb`, `dvd_mode`, and `interlace_coding`.
- Firmware/package ABI: many helpers emit 32-word packages into `__le16` buffers via `copy_packages()`. Register/value payloads in `brctrl_to_package()`, `config_package()`, `seqhead_to_package()`, `avsync_to_package()`, `final_package()`, `audio_to_package()`, and `modet_to_package()` are effectively firmware-facing ABI.
- Dependencies/integration: uses `request_firmware()`, kernel allocators, endian helpers, and many `go7007` fields from `go7007-priv.h`; final entrypoint is `go7007_construct_fw_image()`, presumably consumed by HPI transport code elsewhere.
- Risks: heavy reliance on magic constants and undocumented register addresses; several comments explicitly question fields (“What is this??”), so maintenance is fragile. `go7007_construct_fw_image()` accepts MJPEG/MPEG1/MPEG2/MPEG4 only even though some package builders mention H263, so format support is inconsistent in this visible subset.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-i2c.c`
- Purpose: exposes the GO7007’s onboard I2C engine as a Linux `i2c_adapter`, with both SMBus byte-data support and a very narrow custom `master_xfer()` path for 16-bit register devices.
- Important symbols: register offsets under `SPI_I2C_ADDR_BASE`; status bits `I2C_STATE_MASK` and `I2C_READ_READY_MASK`; shared-board mutex `adlink_mpg24_i2c_mutex`.
- Core flow: `go7007_i2c_xfer()` serializes access with `go->hw_lock`, optionally bridges the Adlink shared bus via `0x3c82`, polls hardware readiness, writes command/address/data registers, and handles single-byte reads or writes.
- Dependencies/integration: depends on `go7007_read_addr()`/`go7007_write_addr()` HPI primitives, `go->status`, `go->board_id`, and Linux I2C core. `go7007_i2c_init()` clones a static adapter template into `go->i2c_adapter`.
- Limits: `go7007_smbus_xfer()` only supports `I2C_SMBUS_BYTE_DATA`; `go7007_i2c_master_xfer()` only accepts “write 2 bytes then read 1” or “write 3 bytes” transactions, mainly for chips like SAA7135.
- Risks/study notes: polling loops sleep up to 1 second total and report the adapter as “hung”; unsupported transaction shapes fail with `-EIO`. Header declares `go7007_i2c_remove()`, but no implementation is visible here.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-loader.c`
- Purpose: minimal USB firmware-loader driver for devices that first enumerate as Cypress FX2-based bootloaders and need external firmware before the main `go7007` driver can bind.
- Important symbols: `struct fw_config` table maps vendor/product IDs to one or two firmware files; `MODULE_FIRMWARE()` publishes those blobs to userspace firmware loaders.
- Core flow: `go7007_loader_probe()` validates the device has exactly one USB configuration, finds the matching firmware entry, then calls `request_firmware()` and `cypress_load_firmware(..., CYPRESS_FX2)` once or twice depending on `fw_name2`.
- Dependencies/integration: depends on USB core, firmware API, and `<cypress_firmware.h>`. Device IDs are separate from the runtime GO7007 IDs, so this module is strictly pre-boot transport.
- Integration role: after successful download the device is expected to re-enumerate in a different personality for the real driver; this loader itself does not keep state.
- Risks/study notes: failures collapse to `-ENODEV` with generic “probe failed”. No retries or checksum logic are visible; correctness depends entirely on the firmware blobs and Cypress loader helper.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-priv.h`
- Purpose: private internal contract for the GO7007 driver family, defining board IDs, sensor/audio capability flags, the central `struct go7007`, and cross-file function prototypes/macros.
- Important symbols: `GO7007_BOARDID_*` identifies supported boards; `GO7007_SENSOR_*` and `GO7007_AUDIO_*` flags describe capture ASIC wiring; custom V4L2 motion-detection control IDs are defined on top of `V4L2_CID_DETECT_CLASS_BASE`.
- `struct go7007_board_info` is the board-description ABI: sensor geometry/rate, audio clocking, declared I2C peripherals, input routing tables, and buffer capability.
- `struct go7007_hpi_ops` abstracts the host interface transport with hooks for reset, interrupt I/O, streaming control, firmware upload, and command sending. Macros like `go7007_write_addr()` wrap these ops.
- `struct go7007` is the shared runtime state: V4L2 device/control state, streaming queues, parser state, motion-detection config/maps, audio callback plumbing, I2C adapter, and HPI transport context.
- Risks/study notes: comments mention an `hpi_lock` mutex, but only `hw_lock`/`serialize_lock` exist in the visible struct, so the comment is stale. Prototypes include functions not shown here (`go7007_i2c_remove`, driver core routines), making this header the main dependency spine for the rest of the subset.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-usb.c`
- Purpose: USB transport/backend for GO7007 capture boards, covering device identification, board-specific capability tables, HPI command transport, EZ-USB I2C transport, URB setup, and probe/disconnect.
- Important symbols: `struct go7007_usb_board` embeds `go7007_board_info`; static `board_*` tables encode sensor/audio/tuner wiring per product. `go7007_usb_id_table` maps USB IDs and device revisions to board IDs.
- HPI transport: two write paths exist, `go7007_usb_ezusb_write_interrupt()` for EZ-USB mediated register access and `go7007_usb_onboard_write_interrupt()` for onboard HPI framing. `go7007_usb_interface_reset()` also resets EZ-USB buffers when needed.
- Streaming path: interrupt URB populates `go->interrupt_value/data`; bulk URBs on video/audio endpoints feed `go7007_parse_video_stream()` and `go->audio_deliver`. `go7007_usb_stream_start/stop()` submit/kill 8 URBs per stream.
- I2C integration: boards with `GO7007_USB_EZUSB_I2C` get a second `i2c_adapter` implemented through vendor requests `0x24/0x25`. This is distinct from the onboard-I2C driver in `go7007-i2c.c`.
- Probe logic: allocates `go7007`, chooses HPI ops, boots the encoder, optionally registers EZ-USB I2C, reclassifies ambiguous XMen IDs into Pelco Endura or Adlink MPG24 by probing I2C/GPIO, detects tuner variants on PX-TV402U, allocates URBs, then calls `go7007_register_encoder()`.
- Risks/study notes: a large amount of board support is encoded as static magic tables and hardcoded endpoint numbers. Error unwinding in `allocfail` always returns `-ENOMEM` even for non-memory failures, which can hide root cause. USB 1.1 use on EZ-USB boards is explicitly warned to corrupt streams.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-v4l2.c`
- Purpose: V4L2/video-buffer/control layer for GO7007, translating board capabilities into ioctls, queue behavior, input/tuner/audio routing, frame metadata, and motion-detection controls.
- Important symbols: `valid_pixelformat()` restricts capture to MJPEG/MPEG1/MPEG2/MPEG4. `set_formatting()` derives encoder policy (`pali`, `gop_size`, `ipb`, `dvd_mode`, aspect ratio) from V4L2 controls and selected pixel format.
- Capture setup: `set_capture_size()` computes allowed geometry from board sensor capabilities, including scaling vs halve/subsample behavior, and pushes active format to the subdev when `GO7007_SENSOR_SCALING` is set.
- Queue/streaming integration: `vb2` ops queue buffers into `go->vidq_active`; `go7007_start_streaming()` locks controls, calls `go7007_start_encoder()`, starts subdev streaming, and toggles a board LED on ADS USBAV-709; `stop_streaming()` resets the encoder and clears queues.
- IOCTL coverage: format/std/input/audio/tuner/frequency/frame-size/frame-interval handlers are all implemented directly against `go7007` state plus `v4l2_subdev_call()`/`call_all()`.
- Motion detection: custom controls populate `go->modet[]` thresholds and copy `V4L2_CID_DETECT_MD_REGION_GRID` into `go->modet_map`; event subscription supports `V4L2_EVENT_MOTION_DET`.
- Risks/study notes: frame-type inference reads hardcoded offsets into encoded payloads, so malformed/short frames would be sensitive. `VIDIOC_ENUMSTD` is intentionally replaced by newer frame-size/frame-interval enumeration for non-TV sensors. Control availability is pruned dynamically based on board flags.

## `sources/bpf-next/drivers/media/usb/go7007/s2250-board.c`
- Purpose: board-specific V4L2 subdevice driver for Sensoray 2250/2251, implementing both video decoder and audio codec control directly over custom USB/I2C vendor transactions rather than reusing generic chip drivers.
- Important symbols: register tables `aud_regs`, `vid_regs`, `vid_regs_fp`, and `vid_regs_fp_pal`; helper accessors `write_reg()`, `write_reg_fp()`, and `read_reg_fp()`; private `struct s2250` state with subdev, controls, standard, input, and audio client.
- Integration role: binds as an I2C client named `"s2250"` on the GO7007 adapter, creates a dummy TLV320 audio client, and exposes subdev ops for `.s_std`, `.s_routing`, `.set_fmt`, audio routing, and control handling.
- Control/config behavior: brightness/contrast/saturation/hue map to VPX3226-like front-processor registers; `s2250_set_fmt()` toggles a scaler-related bit in register `0x12b` depending on height; audio input routing writes TLV320 register `0x08`.
- Dependencies: reaches through `i2c_get_adapdata()` to `struct go7007`, then down to `struct go7007_usb` and raw vendor requests `0x55/0x57/0x58/0x40/0x41`; this is tightly coupled to the USB transport layout duplicated from `go7007-usb.c`.
- Risks/study notes: the file duplicates `struct go7007_usb` and `go7007_usb_vendor_request()` knowledge instead of using a shared interface, so transport changes would easily desynchronize it. Error handling is mostly best-effort and several writes assume the vendor response echo is authoritative.

## `sources/bpf-next/drivers/media/usb/go7007/snd-go7007.c`
- Purpose: ALSA PCM capture frontend for GO7007 audio streams, presenting the board’s USB audio bulk endpoint as a simple stereo 48 kHz capture device.
- Important symbols: module params `index[]`, `id[]`, `enable[]`; runtime state `struct go7007_snd`; fixed hardware caps `go7007_snd_capture_hw`.
- Data path: `parse_audio_stream_data()` is installed into `go->audio_deliver` during `hw_params`, copies incoming USB audio into the ALSA ring buffer, advances `hw_ptr`, tracks period availability, and raises `snd_pcm_period_elapsed()` when enough frames accumulate.
- PCM ops: only one substream is allowed; `trigger(START)` just arms notification, while `STOP` clears indices and availability. `pointer()` reports `hw_ptr`.
- Dependencies/integration: `go7007_usb_read_audio_pipe_complete()` in `go7007-usb.c` calls `go->audio_deliver`; init/registering the card also takes a `v4l2_device` ref via `v4l2_device_get()` so the media device survives while ALSA is open.
- Risks/study notes: format/rate are hardcoded to 16-bit stereo 48 kHz even though `go7007_board_info` carries audio clock parameters for multiple boards. `parse_audio_stream_data()` assumes `gosnd->substream` and runtime are valid when audio callbacks arrive, so ordering between stream transport and ALSA setup matters.

## `sources/bpf-next/drivers/media/usb/gspca/Kconfig`
- Purpose: Kconfig menu for the GSPCA webcam framework and its many USB camera subdrivers.
- Important configuration: top-level `USB_GSPCA` depends on `VIDEO_DEV` and `INPUT || INPUT=n`, and selects `VIDEOBUF2_VMALLOC`. Each subdriver then has its own `USB_GSPCA_*` tristate depending on `VIDEO_DEV && USB_GSPCA`.
- Integration role: enables modular build selection for `gspca_main` plus dozens of chip-specific drivers, and recursively includes subordinate Kconfig files for `gl860`, `m5602`, and `stv06xx`.
- ABI/build relevance: module names are documented in help text and must match the `Makefile` object targets.
- Risks/study notes: this file is declarative only; no code behavior lives here. Dependency gating is broad, so unsupported hardware combinations are managed in probe code rather than Kconfig constraints.

## `sources/bpf-next/drivers/media/usb/gspca/Makefile`
- Purpose: kernel build map for the GSPCA subsystem.
- Important configuration: `obj-$(CONFIG_USB_GSPCA)` builds `gspca_main.o`; each `CONFIG_USB_GSPCA_*` symbol maps to one module/object. Composite object lists like `gspca_main-objs := gspca.o autogain_functions.o` define multi-source modules.
- Integration role: ties the Kconfig symbols to concrete compilation units and subdirectories (`m5602/`, `stv06xx/`, `gl860/`).
- ABI/build relevance: module naming here must match Kconfig help text and exported symbols such as `gspca_expo_autogain`.
- Risks/study notes: purely build metadata, but it shows which subdrivers are standalone modules versus multi-object aggregates.

## `sources/bpf-next/drivers/media/usb/gspca/autogain_functions.c`
- Purpose: shared exported auto-gain/auto-exposure helpers for GSPCA drivers.
- Important symbols: `gspca_expo_autogain()` implements a knee-based algorithm; `gspca_coarse_grained_expo_autogain()` is tailored for devices whose exposure control changes in large steps.
- Dependencies: both consume generic `struct gspca_dev` V4L2 controls (`autogain`, `gain`, `exposure`) and mutate them via `v4l2_ctrl_s_ctrl()`. Debug goes through `gspca_dbg()`.
- Integration role: drivers can call these from frame-processing paths instead of reimplementing exposure heuristics; both are exported with `EXPORT_SYMBOL`.
- Risks/study notes: the helpers assume control ranges/defaults are meaningful and stable. The coarse-grained variant carries internal hysteresis in `gspca_dev->exp_too_low_cnt/high_cnt`, so callers must preserve that state frame to frame.

## `sources/bpf-next/drivers/media/usb/gspca/benq.c`
- Purpose: GSPCA subdriver for the Benq DC E300 USB camera, using custom paired isochronous endpoints rather than the default GSPCA URB setup.
- Important symbols: one-mode `vga_mode` table exposes 320x240 JPEG; `reg_w()` sends vendor control writes; `sd_isoc_irq()` reconstructs JPEG frames from coordinated URBs on endpoints `0x83` and `0x82`.
- Integration role: `sd_config()` advertises `cam.no_urb_create = 1`, so `sd_start()` manually allocates four ISO URBs and their coherent buffers. `sd_stopN()` halts capture and switches the interface to the highest altsetting.
- Packet handling: packets from endpoint `0x83` carry framing metadata (`0x80/0x04` with `0xba/0xbb`), while the paired `0x82` URB carries continuation data; `gspca_frame_add()` assembles the final JPEG stream.
- Dependencies: entirely built on GSPCA framework services plus raw USB control/isoc APIs.
- Risks/study notes: no explicit JPEG end-marker validation, and URB pairing assumes both endpoints remain synchronized by packet index. Allocation failures in `sd_start()` do not free earlier URBs in this visible code path.

## `sources/bpf-next/drivers/media/usb/gspca/conex.c`
- Purpose: GSPCA JPEG subdriver for Conexant `Cx11646` cameras, including firmware/register download, sensor setup, JPEG table programming, stream parsing, and a few image controls.
- Important symbols: large static register/JPEG tables (`cx11646_fw1`, `cxsensor`, `cx_inits_*`, `cxjpeg_*`, `cx_jpeg_init`, `cxjpeg_qtable`); `struct sd` stores brightness/contrast/saturation controls and a synthetic JPEG header.
- Initialization flow: `sd_init()` runs `cx11646_init1()`, `cx11646_initsize()`, firmware upload, sensor init, and base JPEG init. `sd_start()` builds a fresh JPEG header with `jpeg_define()`/`jpeg_set_qual()` and reprograms size/sensor/JPEG state.
- Streaming: `sd_pkt_scan()` looks for `0xff 0xd8` as SOF, injects the synthetic header, and appends packet payloads. This indicates the device stream does not carry a complete standard JPEG header in a directly usable form.
- Controls: brightness and contrast write sensor-side register sequences through `setbrightness()`/`setcontrast()`; saturation is folded into those writes by reprogramming register `0x0051`.
- Risks/study notes: the driver is heavily table-driven and opaque, with lots of magic register values and polling. Error paths mostly propagate `gspca_dev->usb_err`; protocol correctness depends on undocumented device behavior captured in these tables.

## `sources/bpf-next/drivers/media/usb/gspca/cpia1.c`
- Purpose: large GSPCA subdriver for Vision CPiA v1 cameras, implementing device command transport, power-state sequencing, sensor/compression/flicker/exposure management, QX3 microscope extras, and frame parsing.
- Important symbols: dense command namespace (`CPIA_COMMAND_*`), `struct cam_params` for mirrored camera state, and `struct sd` for runtime state including automatic exposure/flicker bookkeeping.
- Transport/config: `cpia_usb_transferCmd()` sends 8-byte command blocks over vendor control transfers; `do_command()` and `do_command_extended()` encode/decode camera protocol responses into `cam_params`.
- Streaming setup: `sd_start()` powers the camera up, validates status/version, derives ROI and CIF/QCIF mode from `curr_mode`, programs compression/color/exposure/flicker/frame-rate settings, then starts continuous capture with `InitStreamCap`.
- Runtime adaptation: `monitor_exposure()` and `restart_flicker()` dynamically adjust sensor FPS, exposure, gain, APCOR, and flicker-control state based on frame header telemetry; this is the most algorithmically rich part of the file.
- Controls/integration: V4L2 controls cover brightness/contrast/saturation, power-line frequency, optional QX3 illuminators, and a custom compression-target menu. `sd_pkt_scan()` validates 64-byte frame headers and tracks camera exposure/FPS from those headers.
- Risks/study notes: protocol/state handling is complex and firmware-version-sensitive, especially for `1.02`. Many constants are copied from vendor documentation or Windows-driver behavior, so regressions are likely if sequencing changes.
