## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-reg.h`
- Purpose: register map and bitmask catalog for Conexant `cx23100/101/102` blocks: host/control, AFE, video decoder, VBI, audio/DIF, DPLL, demod-related controls, plus format/input enumerations.
- Important symbols: SAV/EAV/VBI sync markers (`SAV_ACTIVE_VIDEO_FIELD1`, `SAV_VBI_FIELD2`, etc.) feed the line parsers in `cx231xx-video.c` and `cx231xx-vbi.c`; status bits like `FLD_VPRES`/`FLD_HLOCK` are read by input-status IOCTL code; late-file enums map hardware encodings (`VID_FMT_*`, `INPUT_MODE_*`, `OUT_MODE_*`, `PHASE_INC_*`).
- Dependencies/integration: included by `cx231xx.h`, so these macros become the common hardware ABI for the whole cx231xx driver family.
- Risks: macro namespace is extremely broad and flat; there are intentional aliases/redefinitions (`AFE_CTRL`/`AFE_CTRL_C2HH_SRC_CTRL`, `VERSION`/`CHIP_VERSION`, `DIG_PLL_CTL*`/`DPLL_CTRL*`, multiple “Cx231xx redefine” comments), which makes misuse or wrong-block access easy.
- Study notes: the file is grouped by hardware block and register address range; the most immediately used subset in this prompt is the SAV/EAV codes and `GEN_STAT`/`FLD_*` video-status bits.

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-vbi.c`
- Purpose: raw VBI capture path for cx231xx analog devices, covering vb2 queue ops, URB allocation/submission, packet parsing, line assembly, and buffer completion.
- Important symbols/functions: `cx231xx_isoc_vbi_copy()` parses bulk URB payloads by searching SAV/EAV markers; `cx231xx_get_vbi_line()` accepts only `SAV_VBI_FIELD1/2`; `cx231xx_copy_vbi_line()` tracks per-line/per-field state in `struct cx231xx_dmaqueue`; `cx231xx_init_vbi_isoc()`/`cx231xx_uninit_vbi_isoc()` manage URBs and call `cx231xx_capture_start(dev, ..., Vbi)`.
- Dependencies: uses shared parser helpers from `cx231xx-video.c` via declarations in `cx231xx.h` (`cx231xx_find_boundary_SAV_EAV`, `cx231xx_find_next_SAV_EAV`), vb2 APIs, USB bulk URBs, and VBI constants from `cx231xx-vbi.h`.
- Integration role: exported `cx231xx_vbi_qops` is plugged into V4L2 device registration in `cx231xx-video.c`; `dev->vbi_mode` is the state carrier tying queueing, URBs, and copy state together.
- Risks: `memcpy(dma_q->partial_buf, p_buffer + buffer_size - 4, 4)` executes for any `buffer_size > 0`, so short packets `< 4` would underflow the source pointer; stop-streaming only returns queued buffers and relies on other close/uninit paths to actually tear down URBs.
- Study notes: despite `isoc` naming, VBI here is submitted with `usb_fill_bulk_urb`; the copy path stores field 1 and field 2 sequentially in one frame buffer rather than interleaving lines.

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-vbi.h`
- Purpose: VBI-specific public header for queue ops, capture geometry, URB sizing, and function prototypes.
- Important symbols: line ranges/constants (`NTSC_VBI_START_LINE`, `PAL_VBI_LINES`), raw VBI geometry (`VBI_STRIDE`, `VBI_SAMPLES_PER_LINE`), and transfer sizing (`CX231XX_NUM_VBI_PACKETS`, `CX231XX_NUM_VBI_BUFS`).
- Dependencies: declares functions against `struct cx231xx`, `struct cx231xx_dmaqueue`, and `struct urb` without including their defining headers; inclusion order therefore matters.
- Integration role: consumed by both `cx231xx-vbi.c` and `cx231xx-video.c` so the VBI device setup and runtime logic share the same constants.
- Risks: duplicates some geometry concepts that also exist in `cx231xx.h` (`VBI_LINE_LENGTH` vs `VBI_SAMPLES_PER_LINE`/`VBI_STRIDE`), which increases maintenance drift risk.
- Study notes: the line-count macros are field-local counts, not full-frame line counts.

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-video.c`
- Purpose: main analog V4L2 implementation for cx231xx: video/VBI/radio device registration, vb2 queue ops, USB payload parsing, format/standard/input/tuner IOCTLs, and open/close lifecycle.
- Important symbols/functions: single supported pixel format table (`V4L2_PIX_FMT_YUYV` only); parser helpers `cx231xx_find_next_SAV_EAV()`, `cx231xx_get_video_line()`, `cx231xx_copy_video_line()`, `cx231xx_do_copy()`; queue ops `cx231xx_video_qops`; registration entrypoint `cx231xx_register_analog_devices()`.
- Dependencies: wide coupling to `cx231xx.h`, `cx231xx-vbi.h`, vb2/v4l2 core, media-controller APIs, USB URBs, tuner/cx25840 subdev calls, and board/model constants.
- Integration role: this is the bridge from hardware streams to user-visible `/dev/video*`, `/dev/vbi*`, and `/dev/radio*` nodes; it also wires `cx231xx_vbi_qops` from the VBI module into the VBI device.
- Risks: same short-packet boundary-copy risk as VBI (`memcpy(... buffer_size - 4 ...)` after only checking `actual_length > 0`); `cx231xx_do_copy()` silently drops out-of-bounds copies by returning `0`, while caller-side state still advances; there is also substantial duplication with VBI parsing/error-report code.
- Study notes: fielded video is stored with field 2 offset by one line (`_line_size`) and then every completed line advances by `2 * _line_size`; VBI uses raw `memcpy`, while video uses `cx231xx_swab()` to byte-swap UYVY words into the destination.

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx.h`
- Purpose: central internal header for the cx231xx driver family, defining device/board state, stream control structs, shared constants, and inter-module function prototypes.
- Important symbols: `struct cx231xx` is the top-level device object; `struct cx231xx_dmaqueue` carries parser/copy state shared by video and VBI; `struct cx231xx_video_mode` groups queue state plus isoc/bulk transport config; `struct cx231xx_board` describes board-specific wiring and capabilities.
- Dependencies: pulls in USB, V4L2, vb2-vmalloc, RC, cx2341x, and local register/config headers (`cx231xx-reg.h`, `cx231xx-pcb-cfg.h`, `cx231xx-conf-reg.h`).
- Integration role: defines the in-driver ABI between core, I2C, video, VBI, audio, DVB, and board-setup code. The register header is surfaced through this file to most other cx231xx modules.
- Risks: very high coupling; many modules depend on internals of `struct cx231xx`. The `INPUT(nr)` macro implicitly requires a local variable named `dev`, which is convenient but brittle. There are also repeated declarations (`cx231xx_init_extension`, `cx231xx_close_extension`) that suggest header sprawl.
- Study notes: `video_mode`, `vbi_mode`, and `sliced_cc_mode` all reuse the same `cx231xx_video_mode` transport structure; `USE_ISO` selects whether video uses isochronous vs bulk, while VBI code in this subset uses bulk.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/Kconfig`
- Purpose: Kconfig menu for the `dvb-usb-v2` framework and its per-device drivers.
- Important symbols: root `CONFIG_DVB_USB_V2` depends on `DVB_CORE && USB && I2C`; child configs such as `DVB_USB_AF9015`, `DVB_USB_AF9035`, `DVB_USB_MXL111SF`, `DVB_USB_RTL28XXU` add device-specific modules and `select` required demod/tuner helpers.
- Dependencies/integration: this file drives which objects in `drivers/media/usb/dvb-usb-v2/Makefile` are built and which frontend/tuner modules must be available.
- Risks: many `select`s are conditional on `MEDIA_SUBDRV_AUTOSELECT` and sometimes `VIDEO_DEV`, so the final dependency closure is not obvious from a single entry alone.
- Study notes: `DVB_USB_AF9015` explicitly depends on `I2C_MUX`, matching the AF9015 driver’s I2C-gated multi-tuner design in `af9015.c`.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/Makefile`
- Purpose: object-to-config mapping for the `dvb-usb-v2` core and individual USB DVB drivers.
- Important symbols: `dvb_usb_v2-objs := dvb_usb_core.o dvb_usb_urb.o usb_urb.o`; each `obj-$(CONFIG_...) += ...` line emits the corresponding module/object for a Kconfig symbol.
- Dependencies/integration: paired directly with `Kconfig`; include-path additions expose frontend, tuner, and common media headers to all drivers in this directory.
- Risks: naming is mostly normalized as `dvb-usb-<driver>.o`, but `CONFIG_DVB_USB_ZD1301` adds plain `zd1301.o`, which is an inconsistency worth remembering when tracing module names/build outputs.
- Study notes: `mxl111sf` is split into one aggregate USB driver object plus separate `mxl111sf-demod.o` and `mxl111sf-tuner.o`, unlike the simpler single-object drivers.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/af9015.c`
- Purpose: full `dvb-usb-v2` driver for Afatech AF9015 DVB-T receivers: USB control protocol, firmware download/copy, EEPROM config parsing, I2C bridge, frontend/tuner attach, RC polling, stream control, and USB ID table.
- Important symbols/functions: `af9015_ctrl_msg()` is the core control-transaction builder/parser; `af9015_i2c_xfer()` implements the device-specific I2C bridge; `af9015_read_config()` decodes EEPROM into `af9013_platform_data`; `af9015_streaming_ctrl()` toggles EP4/EP5 and TS interfaces; `af9015_probe()` instantiates a regmap over the custom USB transport.
- Dependencies: relies on `dvb_usb_v2` core, `regmap`, AF9013 demod module, multiple tuner modules, RC core, firmware loading, and per-adapter `dvb_attach`/`dvb_module_probe`.
- Integration role: exposes one or two DVB adapters depending on EEPROM `dual_mode`, with mutex-wrapped callback overrides to serialize AF9013/tuner operations around AF9015 firmware sensitivities.
- Risks: transport limits are hard-coded (`BUF_LEN`, I2C write/read lengths), so unsupported message shapes return `-EOPNOTSUPP`; several paths special-case broken hardware/EEPROM data (notably AverMedia overrides), which means behavior depends on USB IDs and EEPROM content as much as on nominal chipset support.
- Study notes: the driver distinguishes demod “memory” access from general I2C access; it also supports copying firmware from the master demod to a slave demod in dual-tuner devices instead of loading both independently.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/af9015.h`
- Purpose: AF9015 private definitions shared by the driver: firmware name, EEPROM layout, command protocol, private state, and remote identifiers.
- Important symbols: `struct req_t` matches the USB control message header fields; `enum af9015_cmd` mirrors device commands (`GET_CONFIG`, `READ_MEMORY`, `COPY_FIRMWARE`, etc.); `struct af9015_state` stores the regmap, command buffer, EEPROM-derived config, frontend/tuner callback shims, and adapter-local state.
- Dependencies: includes `regmap`, `dvb_usb.h`, `af9013.h`, and all tuner headers used in `af9015.c`.
- Integration role: provides the internal ABI between the generic `dvb-usb-v2` hooks and AF9015-specific runtime state.
- Risks: `BUF_LEN` is only `63`, so much of `af9015.c` is organized around that constraint; `af9013_pdata[2]`, client arrays, and callback arrays assume a maximum of two frontends throughout.
- Study notes: EEPROM offsets are arranged as tuner-1 and tuner-2 blocks separated by `AF9015_EEPROM_OFFSET`; the driver’s remote autodetection uses both explicit IDs and hashed EEPROM content.
