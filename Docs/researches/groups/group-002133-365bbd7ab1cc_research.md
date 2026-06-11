## `sources/bpf-next/drivers/media/i2c/ccs/smiapp-reg-defs.h`
Purpose: register map and bitfield catalog for MIPI CCS/SMIA/SMIA++ camera sensors. It is a pure definition header, not executable logic.

Important symbols/configuration: hundreds of `SMIAPP_REG_*` macros encode typed CCI register addresses via `CCI_REG8/16/32`; parameterized macros such as `SMIAPP_REG_U16_FRAME_FORMAT_DESCRIPTOR_2(n)` and `SMIAPP_REG_U8_BINNING_TYPE_n(n)` define indexed register windows; capability/format constants define semantic values for orientation, signalling mode, scaling, binning, pixel order, frame/data format descriptors, and standby/reset behavior.

Dependencies: `<media/v4l2-cci.h>` supplies the `CCI_REG*` helpers and `CCS_FL_FLOAT_IREAL`; `<linux/bits.h>` supplies `BIT()` for bit masks.

Integration role: shared ABI-style contract between sensor drivers and generic CCS/SMIA handling code. The typed register macros matter because later code can distinguish 8/16/32-bit transactions and special float-encoded registers.

Risks: bounds on indexed macros are only comments, not enforced; consumers must honor them. The file mixes raw numeric enums with bit masks, so misuse is easy if caller code does not track register width and encoding.

Study notes: the file is easiest to read by grouping registers into identity, format discovery, streaming control, timing/crop/scale, transport, correction/ISP, actuator/flash, and capability blocks.

## `sources/bpf-next/drivers/media/i2c/cs3308.c`
Purpose: minimal V4L2 I2C subdevice driver for the Cirrus Logic CS3308 8-channel analog volume controller.

Important symbols/configuration: `cs3308_write/read()` are thin SMBus byte helpers; `cs3308_probe()` validates SMBus byte support, probes register `0x1c` for a chip signature nibble `0xe0`, allocates a bare `struct v4l2_subdev`, initializes it, powers channels up, sets per-channel volume registers `1..8` to `0xd2`, and unmutes via `0x0a`.

Dependencies: Linux I2C/SMBus, V4L2 subdevice core, and optional `CONFIG_VIDEO_ADV_DEBUG` register peek/poke hooks.

Integration role: exposes the chip as a V4L2 subdevice with only core debug ops; there are no standard V4L2 controls or routing/audio ops, so board-level drivers likely treat it as a simple programmable attenuator.

Risks: probe and initialization ignore write failures; remove manually `kfree`s the subdev because probe used plain allocation, unlike newer devm-based drivers. Functionality is intentionally narrow, so higher-level audio policy must live elsewhere.

Study notes: this is a good example of an older “register script on probe” style media-I2C helper with almost no runtime state.

## `sources/bpf-next/drivers/media/i2c/cs5345.c`
Purpose: V4L2 subdevice driver for the CS5345 stereo audio ADC, with basic routing, mute, volume, and status reporting.

Important symbols/configuration: `struct cs5345_state` owns the subdev plus a `v4l2_ctrl_handler`; `cs5345_s_routing()` programs input selection through registers `0x09` and `0x05`; `cs5345_s_ctrl()` maps `V4L2_CID_AUDIO_MUTE` to register `0x04` bit `0x80` and `V4L2_CID_AUDIO_VOLUME` to registers `0x07/0x08`; `cs5345_log_status()` interprets live input/mute/volume state.

Dependencies: V4L2 control framework, I2C SMBus byte access, and audio subdev ops.

Integration role: a more complete audio subdevice than `cs3308`, exposing standard V4L2 audio controls and `.s_routing` so bridge drivers can switch analog inputs and manage volume/mute through common interfaces.

Risks: no chip-ID validation beyond bus capability; control callbacks ignore SMBus return codes; routing accepts only low-nibble inputs `0..6` and silently uses the high nibble for register `0x05`, so callers must encode input bits correctly.

Study notes: compare with `cs53l32a.c` to see the common V4L2-control pattern for small audio codecs/ADCs.

## `sources/bpf-next/drivers/media/i2c/cs53l32a.c`
Purpose: V4L2 subdevice driver for the CS53L32A audio ADC used on Adaptec AVC boards, with source selection and gain/mute control.

Important symbols/configuration: `struct cs53l32a_state` mirrors the CS5345 pattern; `cs53l32a_s_routing()` exposes three logical inputs because physical input 2 can bypass or pass through the PGA; `cs53l32a_s_ctrl()` maps mute to register `0x03` (`0xf0` vs `0x30`) and volume to per-channel registers `0x04/0x05`; probe seeds registers `0x01..0x07` with a board-specific default script.

Dependencies: SMBus byte access, V4L2 controls, V4L2 audio subdev routing, and optional debug logging through the module parameter `debug`.

Integration role: board-support glue for a specific audio ADC setup; unlike `cs5345`, probe forcibly applies a known-good register image for Adaptec 2010/2410 hardware before exposing controls.

Risks: no hardware identity check; initialization and control writes ignore return codes; `client->name` is rewritten if no `i2c_device_id` is present, reflecting older probe conventions.

Study notes: the two probe-time register dump loops are useful for understanding the intended power-on vs configured register state.

## `sources/bpf-next/drivers/media/i2c/cx25840/Kconfig`
Purpose: Kconfig entry for enabling the Conexant CX2584x decoder driver.

Important symbols/configuration: `config VIDEO_CX25840` is `tristate`, depends on `VIDEO_DEV && I2C`, and builds module `cx25840` when selected as `M`.

Dependencies: kernel media core and I2C support.

Integration role: build gate for the multi-object driver assembled in the adjacent `Makefile`.

Risks: none in logic; the main research value is identifying the top-level symbol that controls compilation.

Study notes: this symbol gates all of `cx25840-core.o`, `-audio.o`, `-firmware.o`, `-vbi.o`, and `-ir.o`.

## `sources/bpf-next/drivers/media/i2c/cx25840/Makefile`
Purpose: object composition for the `cx25840` module.

Important symbols/configuration: `cx25840-objs := cx25840-core.o cx25840-audio.o cx25840-firmware.o cx25840-vbi.o cx25840-ir.o`; `obj-$(CONFIG_VIDEO_CX25840) += cx25840.o`.

Dependencies: `CONFIG_VIDEO_CX25840` from Kconfig.

Integration role: shows the internal module split: core device logic, audio routing/controls, firmware upload, VBI handling, and IR controller support.

Risks: none in behavior, but it defines the visible source subset boundary for this driver family.

Study notes: this file confirms `cx25840-core.c` is the orchestration point and the other source files are linked as private implementation units.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-audio.c`
Purpose: audio-clock programming, audio-path selection, and V4L2 audio control handlers for the cx25840 family and related AV cores.

Important symbols/configuration: `cx25840_set_audclk_freq()` is the main register-script engine for 32/44.1/48 kHz, with separate tables for serial vs non-serial audio input and cx2583x exceptions; `cx23885_set_audclk_freq()` and `cx231xx_set_audclk_freq()` override parts of that logic for newer silicon; `cx25840_audio_set_path()` handles reset/mute/microcontroller sequencing around path changes; `cx25840_audio_s_ctrl()` maps volume/bass/treble/balance into low-level registers.

Dependencies: `cx25840-core.h` helpers such as `cx25840_write4`, `cx25840_and_or`, `to_state`, and model predicates like `is_cx2583x()`.

Integration role: this file is the audio-specific backend used by `cx25840-core.c` during input changes, control setup, and `.s_clock_freq` dispatch. It is where most sample-rate-dependent magic numbers live.

Risks: many frequencies are hard-coded register tables with comments noting reference-frequency mismatches and missing validated values; some unsupported cases intentionally “do nothing” instead of returning failure. Runtime code assumes register writes succeed.

Study notes: the repeated `src1_ctl` and `src3/4/6_ctl` programming blocks are the key to understanding rate conversion behavior across chip families.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-core.c`
Purpose: main cx25840-family V4L2 subdevice driver: detection, reset/init, standard selection, routing, scaling, controls, IRQ service, DIF setup, and subdev ops registration.

Important symbols/configuration: low-level I2C helpers `cx25840_write/read/write4/read4/and_or`; model-specific init paths `cx25840_initialize`, `cx23885_initialize`, `cx231xx_initialize`, `cx25836_initialize`; routing/standard logic in `set_input()`, `input_change()`, `set_v4lstd()`, `cx25840_std_setup()`, and `cx23888_std_setup()`; media/V4L2 entrypoints in `cx25840_*_ops`; giant `ifhz_coeffs` table plus `cx23885_dif_setup()` configure the digital IF filter.

Dependencies: V4L2 subdevice/control/tuner/VBI APIs, media controller APIs, math helpers, workqueues for async firmware loading, and the private helpers declared in `cx25840-core.h` plus IR/VBI/audio companion objects.

Integration role: central orchestrator for the whole cx25840 module. It probes hardware variants, creates state and controls, delegates audio/VBI/IR behavior to sibling files, and exposes one unified subdevice interface across cx2583x, cx2584x, cx2388x AV cores, and CX231xx AV core.

Risks: heavily register-script-driven and variant-sensitive, with many silent assumptions about board wiring, tuner IFs, crystal rates, and undocumented reset sequences. Some legacy paths ignore write errors, use magic constants extensively, or carry comments indicating incomplete understanding. `set_input()` is especially dense and mixes video muxing, audio muxing, DIF control, ADC mode, and I2S setup.

Study notes: read in layers: 1) probe/model detection, 2) reset/init path per silicon family, 3) standard setup, 4) routing/input change flow, 5) V4L2 ops table. The `generic_mode` branch is important because it disables some ivtv-specific assumptions and enables video-output configuration control.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-core.h`
Purpose: private interface and shared state definition for the cx25840 multi-file driver.

Important symbols/configuration: `enum cx25840_model` enumerates supported silicon families; `struct cx25840_state` contains device identity, V4L2 subdev/control state, routing/audio/video standard state, firmware-load synchronization objects, optional media pads, and IR private pointer; inline predicates `is_cx2583x/is_cx2584x/is_cx231xx/is_cx2388x/...` centralize model tests.

Dependencies: V4L2 core/controls, I2C, and public `media/drv-intf/cx25840.h` types used indirectly through fields like `enum cx25840_video_input`.

Integration role: shared ABI for the five cx25840 implementation objects. It exposes the internal helpers and companion entrypoints (`cx25840_audio_set_path`, `cx25840_loadfw`, VBI and IR hooks) used across compilation units.

Risks: comments reveal historical naming mismatches (`cx25850-*` in section headers) and the header exports many internals, so module pieces are tightly coupled.

Study notes: this is the quickest way to map persistent device state before diving into the larger `.c` files.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-firmware.c`
Purpose: firmware upload support for cx25840-family AV cores.

Important symbols/configuration: `FWSEND` limits each I2C firmware chunk to 48 bytes; `get_fw_name()` selects firmware image by model unless overridden by module parameter `firmware`; `start_fw_load()` and `end_fw_load()` manipulate download/addressing registers; `cx25840_loadfw()` requests firmware, streams it with leading bytes `{0x08, 0x02}`, restores cx2388x GPIO state, and verifies the loaded byte count via registers `0x800/0x801`.

Dependencies: kernel firmware loader, V4L2 logging, core I2C helpers from `cx25840-core.h`.

Integration role: invoked asynchronously from core init/reset flows via `cx25840_work_handler`, allowing long firmware uploads without blocking the calling path as severely.

Risks: upload success is checked only by matching the final firmware byte count to the chip-side address counter; there is no checksum validation. Failure paths during transfer release firmware but do not call `end_fw_load()`, so the device may remain in download mode after an error.

Study notes: note the different firmware names: `v4l-cx23885-avcore-01.fw`, `v4l-cx231xx-avcore-01.fw`, and `v4l-cx25840.fw`.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-ir.c`
Purpose: integrated IR receiver/transmitter support for cx25840-related AV cores, mainly CX23885/CX23887 AV cores.

Important symbols/configuration: large register/mask block for the IR engine; `struct cx25840_ir_state` caches RX/TX parameters, clock dividers, inversion flags, and RX FIFO; helper math converts between carrier frequency, pulse widths, clock dividers, filter counts, and raw FIFO records; `cx25840_ir_irq_handler()` drains hardware RX FIFO into a software `kfifo` and emits V4L2 IR notifications; `cx25840_ir_rx_s_parameters()` and `cx25840_ir_tx_s_parameters()` program the hardware from `v4l2_subdev_ir_parameters`.

Dependencies: `rc-core`, `kfifo`, V4L2 IR subdev API, and shared cx25840 core helpers for register access and model tests.

Integration role: optional IR subdevice facet attached from `cx25840_probe()`. It is wired into core IRQ handling and core status logging, but only partially implemented on transmit.

Risks: TX support is explicitly incomplete; `tx_write()` mostly just enables TX FIFO service interrupts and pretends success. IR functionality is intentionally restricted by model checks: CX23888 has no IR on the AV core here, and non-CX23885/7 variants are mostly unsupported.

Study notes: the RX path is the mature part. Focus on how raw hardware FIFO records are turned into `struct ir_raw_event` with duration, pulse/space polarity, and timeout markers.

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-vbi.c`
Purpose: raw and sliced VBI configuration plus decoded-line parsing for cx25840-family devices.

Important symbols/configuration: `cx25840_g_sliced_fmt()` maps hardware line-control registers to V4L2 sliced services using `lcr2vbi`; `cx25840_s_raw_fmt()` and `cx25840_s_sliced_fmt()` reprogram standard-dependent VBI offsets and ancillary-data/raw-VBI enable bits; `cx25840_decode_vbi_line()` parses captured VBI payloads into Teletext, WSS, closed captions, or VPS, using `odd_parity()` and `decode_vps()`.

Dependencies: V4L2 VBI APIs and core helpers like `cx25840_std_setup()` and `state->vbi_regs_offset`.

Integration role: the `.vbi` subdev ops backend for the cx25840 core. It bridges chip-specific line-control registers and on-wire payload formats to V4L2 sliced/raw VBI abstractions.

Risks: comments note generic-mode gaps; several register writes are hard-coded around legacy layouts. Decode logic trusts a specific framing pattern (`0xff 0xff` plus `0x55/0x91`), so malformed or variant payloads are dropped as type 0.

Study notes: the PAL/NTSC split mainly affects valid line ranges and VBI offset programming; `state->vbi_regs_offset` handles CX23888’s displaced register map.

## `sources/bpf-next/drivers/media/i2c/ds90ub913.c`
Purpose: V4L2/media driver for the TI DS90UB913A-Q1 FPD-Link III serializer, including regmap-backed device control, GPIO exposure, clock output registration, V4L2 subdevice routing, and remote I2C adapter hookup.

Important symbols/configuration: `struct ub913_data` holds regmap, clock, gpiochip, subdev/media routing state, notifier linkage to an upstream source subdevice, enabled stream mask, and platform data; `ub913_formats[]` defines supported bus-code translation from 2x8 YUV inputs to 1x16 outputs; pad ops implement stream enable/disable forwarding, routing, and format propagation; `ub913_gpiochip_probe()` exposes only 2 GPIOs because GPIO3/4 are reserved in oscillator mode; `ub913_hw_init()` validates mode stability, initializes I2C timing, and sets pixel-clock polarity from firmware node data.

Dependencies: regmap, clk framework, gpiochip, I2C ATR, V4L2 async notifier/media graph APIs, and platform data from `<media/i2c/ds90ub9xx.h>`.

Integration role: acts as a media bridge between an upstream image source and a serialized link, forwarding stream control to the bound source subdevice and optionally creating a remote I2C adapter for devices behind the link.

Risks: driver requires platform data and external `clkin`; no fallback path exists for clockless mode even though comments say hardware can support it. Format support is intentionally narrow despite a misleading comment mentioning RAW10. GPIO direction is hard-coded as output-only in this implementation. Active routing/format changes are blocked once streams are enabled.

Study notes: follow the lifecycle as parse DT -> hw init -> gpiochip -> clkout -> V4L2 subdev/notifier -> ATR adapter. The async notifier is central because this device sits in the middle of a media graph rather than producing frames itself.
