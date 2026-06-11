## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-dvb.c`
- Purpose: DVB extension for `em28xx`; owns frontend attachment, TS USB streaming, demux/dmxdev registration, suspend/resume, and board-specific digital bring-up.
- Important symbols: `struct em28xx_dvb`; `em28xx_start_streaming()` / `em28xx_stop_streaming()`; feed refcounting in `em28xx_start_feed()` / `em28xx_stop_feed()`; `em28xx_register_dvb()`; giant `em28xx_dvb_init()` switch over `dev->model`; many static demod/tuner config structs and GPIO/I2C init scripts.
- Dependencies/integration: sits on `em28xx` core USB/I2C helpers from [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h), Linux DVB core (`dvb_register_adapter`, `dvb_dmx_init`, `dvb_net_init`), and many external demod/tuner modules probed via `dvb_attach()` or `dvb_module_probe()`. It also bridges some hybrid boards back to analog via `dev->em28xx_set_analog_freq`.
- Risks/study notes: board support is largely table/script driven and highly stateful; several paths manually override gate control, share tuner state across frontends, or depend on legacy GPIO APIs. Error unwinding is careful but complex; the main thing to study is the per-board init path in `em28xx_dvb_init()` plus how TS mode/altsetting selection interacts with `dev->board.has_dual_ts`.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-i2c.c`
- Purpose: I2C transport layer for `em28xx`, covering three hardware algorithms: normal `em28xx`, legacy `em2800`, and `em25xx` bus B.
- Important symbols: timeout logic in `em28xx_i2c_timeout()`; backend send/recv helpers (`em28xx_i2c_*`, `em2800_i2c_*`, `em25xx_bus_B_*`); adapter entrypoint `em28xx_i2c_xfer()`; EEPROM/hash helpers `em28xx_i2c_eeprom()` and `em28xx_hash_mem()`; adapter registration in `em28xx_i2c_register()`.
- Dependencies/integration: uses low-level USB register access callbacks from `struct em28xx`; exposes a normal kernel `i2c_algorithm`; bus switching is done by toggling `EM2874_I2C_SECONDARY_BUS_SELECT` in `EM28XX_R06_I2C_CLK`; EEPROM parsing feeds `dev->hash`, `dev->eedata`, `dev->analog_xfer_mode`, and board detection inputs.
- Risks/study notes: there are hard payload limits (4 bytes on `em2800`, 64 elsewhere) and several backend-specific quirks; comments explicitly note false positives on bus B probing and zero-length/no-device oddities on secondary buses. The visible protocol is 7-bit I2C at the API boundary but helpers shift to 8-bit addresses internally, so address handling is worth tracing carefully.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-input.c`
- Purpose: IR/input extension for `em28xx`; supports both external I2C IR receivers and internal bridge polling, plus board-defined non-IR buttons like snapshot/illumination.
- Important symbols: `struct em28xx_IR`; external decoders `em28xx_get_key_*`; internal pollers `default_polling_getkey()` and `em2874_polling_getkey()`; protocol switching in `em28xx_ir_change_protocol()`; delayed-work loops `em28xx_ir_work()` and `em28xx_query_buttons()`.
- Dependencies/integration: built on rc-core, input core, and `em28xx` register/I2C helpers; button handling also consumes board LED/button metadata from `struct em28xx_board` in [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h).
- Risks/study notes: a visible bug candidate is `em28xx_probe_i2c_ir()` returning `-ENODEV` while `em28xx_ir_init()` only treats `0` as failure, so a missing I2C IR device may flow through as an invalid 16-bit address. Also verify rc-core ownership semantics around `rc_unregister_device()` followed by `rc_free_device()`, and note the driver relies on polling rather than interrupts throughout.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-reg.h`
- Purpose: central register/bitfield contract for the `em28xx` family, including endpoints, chip IDs, GPIO/I2C/IR/TS registers, and built-in decoder constants.
- Important symbols: `EM28XX_R06_I2C_CLK`, `EM28XX_R0F_XCLK`, `EM28XX_R27_OUTFMT`, `EM2874_R5F_TS_ENABLE`, `EM2874_R80_GPIO_P0_CTRL`, `enum em28xx_chip_id`, plus many format and GPIO masks.
- Dependencies/integration: included by [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h) and then consumed across video/DVB/input/I2C code; these values are effectively the ABI between driver logic and bridge silicon.
- Risks/study notes: comments already document chip-family divergence and register reuse, especially around `0x34/0x35` and camera-bridge behavior. This file is the fastest way to decode “magic” writes elsewhere, but some fields are only partially understood.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-v4l.h`
- Purpose: tiny interface header that exposes analog streaming/VBI entrypoints shared between video and VBI code.
- Important symbols: `em28xx_start_analog_streaming()`, `em28xx_stop_vbi_streaming()`, and `em28xx_vbi_qops`.
- Dependencies/integration: lets [em28xx-vbi.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c) reuse streaming control implemented in [em28xx-video.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c).
- Risks/study notes: minimal surface area, but it also shows that VBI is not independently streamed; it is a queue/view over the analog capture path owned by the video module.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c`
- Purpose: VB2 queue operations for raw VBI capture.
- Important symbols: `vbi_queue_setup()`, `vbi_buffer_prepare()`, `vbi_buffer_queue()`, and exported `em28xx_vbi_qops`.
- Dependencies/integration: uses `struct em28xx_v4l2` dimensions from `dev->v4l2`; queues buffers onto `dev->vbiq.active`; delegates actual start/stop and data movement to [em28xx-video.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c).
- Risks/study notes: intentionally thin; it only sizes and enqueues buffers. All real framing semantics live in the analog URB parser, so VBI behavior must be studied together with `process_frame_data_em28xx()` and `em28xx_copy_vbi()` in the video file.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-video.c`
- Purpose: main V4L2 analog/video/VBI/radio implementation for `em28xx`, including format negotiation, scaler/crop programming, URB parsing, vb2 queues, ioctls, media-controller entities, and device registration.
- Important symbols: format table `format[]`; resolution path `em28xx_set_outfmt()` / `em28xx_resolution_set()` / `em28xx_scaler_set()`; URB parsing `process_frame_data_em28xx()` and `process_frame_data_em25xx()`; streaming control `em28xx_start_analog_streaming()` / `em28xx_stop_streaming()` / `em28xx_stop_vbi_streaming()`; file lifecycle `em28xx_v4l2_open()` / `em28xx_v4l2_close()` / `em28xx_v4l2_init()`.
- Dependencies/integration: depends on `em28xx` core USB/I2C/audio helpers, subdevices via V4L2 async-style probing, VB2, media controller, tuner APIs, and the shared VBI queue ops from [em28xx-vbi.c](sources/bpf-next/drivers/media/usb/em28xx/em28xx-vbi.c). It is the analog counterpart to the DVB module.
- Risks/study notes: this file contains many hardware-specific “FIXME/not clear” comments and magic register scripts, especially for built-in `EM2828X` decoding. Visible correctness risks include ignoring the return value of `em28xx_set_alternate()`, taking a resource in `em28xx_start_analog_streaming()` before `em28xx_init_usb_xfer()` can fail, and using hardcoded `usb_set_interface(udev, 0, 0)` on close while most code uses `dev->ifnum`.

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx.h`
- Purpose: central shared header for the `em28xx` subsystem; defines board IDs, driver-wide constants, core structs, enums, and cross-module function declarations.
- Important symbols: `struct em28xx`, `struct em28xx_v4l2`, `struct em28xx_buffer`, `struct em28xx_usb_ctl`, `struct em28xx_board`, `struct em28xx_ops`; board ID enum-like defines; resource/mode constants; `INPUT(nr)` convenience macro.
- Dependencies/integration: this is the cohesion point for all `em28xx` extensions (audio, DVB, RC, V4L2). It exposes the shared device state each extension mutates and the helper API implemented elsewhere.
- Risks/study notes: state is broad and highly shared, with many mode flags, reference counts, work items, and per-board behaviors coexisting in one struct. The `INPUT(nr)` macro implicitly depends on a local `dev` symbol, which increases coupling and makes static reasoning harder.

## `sources/bpf-next/drivers/media/usb/go7007/Kconfig`
- Purpose: Kconfig surface for the `go7007` USB MPEG-encoder driver family.
- Important symbols/config: `VIDEO_GO7007`, `VIDEO_GO7007_USB`, `VIDEO_GO7007_LOADER`, and `VIDEO_GO7007_USB_S2250_BOARD`; selects VB2 vmalloc, tuner, Cypress firmware, ALSA PCM, and several media subdevices under `MEDIA_SUBDRV_AUTOSELECT`.
- Dependencies/integration: expresses that the base encoder depends on `VIDEO_DEV`, `I2C`, `SND`, and `USB`, while USB transport, firmware loader, and Sensoray board support are layered options.
- Risks/study notes: `VIDEO_GO7007_LOADER` defaults to `y`, so firmware-loader code is expected in most builds. The selected subdevice set tells you the driver is tightly coupled to legacy analog decoder/audio chips.

## `sources/bpf-next/drivers/media/usb/go7007/Makefile`
- Purpose: build composition for the `go7007` driver family.
- Important symbols/config: `go7007-y := go7007-v4l2.o go7007-driver.o go7007-i2c.o go7007-fw.o snd-go7007.o`; per-module objects for `go7007-usb`, `go7007-loader`, and `s2250`; conditional include path via `ccflags-$(CONFIG_VIDEO_GO7007_LOADER:m=y)`.
- Dependencies/integration: shows the visible module split: core encoder object, USB transport module, firmware loader module, and a separate Sensoray board module.
- Risks/study notes: the loader include-path tweak suggests the loader depends on shared media-common headers when built as a module. This file is the quickest map of code ownership inside the `go7007` directory.

## `sources/bpf-next/drivers/media/usb/go7007/go7007-driver.c`
- Purpose: core, bus-agnostic control path for `go7007`: firmware boot/reset, board-specific encoder init, I2C subdevice bring-up, stream start, and MPEG/MJPEG frame parsing with motion-detection event support.
- Important symbols: firmware path `go7007/go7007fw.bin`; boot/reset helpers `go7007_load_encoder()`, `go7007_boot_encoder()`, `go7007_reset_encoder()`; registration path `go7007_register_encoder()`; stream start `go7007_start_encoder()`; parser `go7007_parse_video_stream()` with `STATE_*` machine; motion helpers `go7007_motion_regions()` / `go7007_set_motion_regions()`.
- Dependencies/integration: relies on `go7007-priv.h`, HPI ops callbacks, onboard I2C init, V4L2 subdevices, ALSA init, firmware loading, and bus-specific code supplying `go7007_send_firmware()`, `go7007_stream_start()`, and interrupt transport.
- Risks/study notes: error handling is legacy-style and often returns plain `-1` instead of precise errno values. The parser is stateful across USB chunks and recognizes embedded timestamp/VBI/motion metadata, but VBI payload is effectively skipped here; if debugging capture corruption, study `go->state`, `frame_boundary()`, and how oversized frames are dropped.
