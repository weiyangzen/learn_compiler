## `sources/bpf-next/drivers/media/radio/radio-miropcm20.c`
- Purpose: singleton ISA/V4L2 radio driver for the Miro PCM20, with RDS data surfaced as V4L2 controls rather than read() blocks.
- Key symbols/config: `struct pcm20`, `rds_cmd()` bit-bangs the ACI RDS port, `pcm20_setfreq()` translates V4L2 frequency units to ACI tune commands, `pcm20_thread()` polls RDS every 2s and updates `V4L2_CID_RDS_RX_*` controls; module param `radio_nr`.
- Dependencies/integration: hard-depends on `snd_miro_aci` from ALSA (`snd_aci_get_aci()`, `snd_aci_cmd()`), uses the V4L2 control/event framework and a per-device `video_device` mutex.
- Risks/study notes: many hardware magic constants/delays; `rds_write()` ignores per-byte write failures; RDS thread accesses device state outside the `video_device` lock; this is a good example of legacy hardware-specific protocol glue wrapped in modern V4L2 control APIs.

## `sources/bpf-next/drivers/media/radio/radio-mr800.c`
- Purpose: USB FM radio driver for the AverMedia MR 800; handles control/tuning only, not audio transport.
- Key symbols/config: `amradio_send_cmd()` builds the 8-byte USB command envelope and optional follow-up phase; `amradio_set_freq()`, `amradio_set_mute()`, `amradio_set_stereo()`, `vidioc_s_hw_freq_seek()` implement core radio operations; module param `radio_nr`.
- Dependencies/integration: bulk USB transfers on fixed endpoints, V4L2 tuner/ioctl/control APIs, suspend/resume hooks, and `video_device.lock` for serialization.
- Risks/study notes: suspend/resume is explicitly marked unfinished; seek logic depends on firmware-specific magic buffer `buf`; shared `radio->buffer` is reused for command TX/RX state, so understanding call serialization matters.

## `sources/bpf-next/drivers/media/radio/radio-raremono.c`
- Purpose: USB HID driver for Thanko’s Raremono AM/FM/SW receiver, exposing three frequency bands through V4L2.
- Key symbols/config: `bands[]` defines FM/AM/SW ranges, `raremono_cmd_main()` sends the main HID frequency command, `vidioc_enum_freq_bands()` advertises per-band capabilities, and probe performs an extra device-ID read to distinguish this device from Si470x hardware sharing the same USB IDs.
- Dependencies/integration: uses `usb_control_msg()` HID-class requests, V4L2 radio ioctls, and a minimal `v4l2_device`/`video_device` wrapper.
- Risks/study notes: band selection in `vidioc_s_frequency()` is heuristic from frequency thresholds, not explicit user band choice; no mute/seek/RDS support; initial `raremono_cmd_main()` call in probe ignores its return value.

## `sources/bpf-next/drivers/media/radio/radio-rtrack2.c`
- Purpose: RadioTrack II ISA driver implemented on top of the shared `radio-isa` framework.
- Key symbols/config: `zero()`/`one()` emit the hardware bit patterns, `rtrack2_s_frequency()` serializes a 15-bit frequency word after a fixed preamble, `rtrack2_g_signal()` reads signal presence, and module params `io[]`/`radio_nr[]` support up to two cards.
- Dependencies/integration: delegates most V4L2/device plumbing to `radio-isa.h`; this file is almost entirely the board-specific frequency/mute/signal logic.
- Risks/study notes: heavily timing- and port-sequence-driven with little abstraction; stereo capability is declared via framework metadata rather than custom logic here.

## `sources/bpf-next/drivers/media/radio/radio-sf16fmi.c`
- Purpose: ISA/ISAPnP driver for SF16-FMI/FMP/FMD cards using an LM7000 tuner synthesizer.
- Key symbols/config: `struct fmi`, `fmi_set_pins()` is the LM7000 callback, `fmi_getsigstr()` performs the signal-strength probe, `fmi_set_freq()` clamps and rounds to the hardware step size, module params `io` and `radio_nr`.
- Dependencies/integration: depends on `lm7000_set_freq()`, old ISA PnP APIs, raw I/O ports, and standard V4L2 control/event handling.
- Risks/study notes: single global device state; probe path mixes manual port probing with PnP attach/activate; `fmi_getsigstr()` sleeps while holding the device mutex, so signal reads can block other operations noticeably.

## `sources/bpf-next/drivers/media/radio/radio-sf16fmr2.c`
- Purpose: ISA/PnP driver for SF16-FMR2/FMD2 cards, using the generic `snd_tea575x` helper and optional external volume/balance hardware.
- Key symbols/config: `fmr2_tea_ops` maps TEA575x pin access to raw I/O, `tc9154a_set_attenuation()` drives the optional PT2254A/TC9154A-like volume chip, `fmr2_tea_ext_init()` conditionally adds `V4L2_CID_AUDIO_VOLUME` and `V4L2_CID_AUDIO_BALANCE`.
- Dependencies/integration: integrates with `media/drv-intf/tea575x.h`, ISA and PnP registration, V4L2 controls, and per-card `snd_tea575x_init()/exit()`.
- Risks/study notes: mixed ISA/PnP detection with global card arrays; `snd_tea575x_init()` failure path in `fmr2_probe()` releases I/O space but does not visibly unregister the already-registered `v4l2_device`; most card behavior is inherited from the shared TEA575x layer, so this file is mainly board wiring.

## `sources/bpf-next/drivers/media/radio/radio-shark.c`
- Purpose: USB driver for Griffin radioSHARK, using the generic TEA575x helper for tuning and optional LED-class integration for device LEDs.
- Key symbols/config: `shark_write_val()`/`shark_read_val()` map TEA575x state to USB interrupt messages, `shark_led_work()` batches LED updates, `SHARK_USE_LEDS` conditionally compiles LED support, and the USB ID match includes `bcdDevice` to distinguish radioSHARK from radioSHARK2.
- Dependencies/integration: depends on `snd_tea575x`, USB interrupt endpoints `0x83/0x05`, V4L2 core, and optionally `led_classdev`.
- Risks/study notes: stereo status is inferred rather than read because the device cannot report the mono/stereo pin; LED control and tuner control share the same USB buffer and device, so serialized access assumptions matter.

## `sources/bpf-next/drivers/media/radio/radio-shark2.c`
- Purpose: USB driver for Griffin radioSHARK2, built on the reusable `radio_tea5777` helper rather than the TEA575x path used by the older device.
- Key symbols/config: `shark_write_reg()`/`shark_read_reg()` implement TEA5777 register transport over USB, `debug` module param enables `v4l2_dbg()`, LED support is simpler than radioSHARK1, and `tea.write_before_read = true` models a device quirk.
- Dependencies/integration: uses `radio-tea5777.h`, USB interrupt pipes, V4L2, and optional LED class support.
- Risks/study notes: board logic is thin because most radio behavior lives in `radio-tea5777.c`; resume path only reapplies frequency and LED state, so any other volatile chip state must be reconstructed by the helper.

## `sources/bpf-next/drivers/media/radio/radio-si476x.c`
- Purpose: full-featured V4L2 radio frontend for SI4761/64/68 chips managed through the SI476x MFD core, including AM/FM mode switching, hardware seek, RDS readout, controls, and debugfs.
- Key symbols/config: `struct si476x_radio_ops` abstracts FM vs AM command sets; `si476x_ctrls[]` defines custom controls for thresholds, harmonics, diversity, and inter-chip link; `si476x_radio_change_func()` power-cycles the core when switching AM/FM functions; file ops read RDS blocks from `core->rds_fifo`.
- Dependencies/integration: depends on `media/drv-intf/si476x.h`, `si476x-core` MFD/regmap services, V4L2 controls/events, debugfs, and platform-device registration.
- Risks/study notes: several debugfs readers use `radio->ops->rds_blckcnt` as a generic capability gate, which looks like a copy/paste mistake for `agc_status`/`rsq_status`; probe/remove/free paths call `v4l2_ctrl_handler_free(radio->videodev.ctrl_handler)` even though the handler is stored in `radio->ctrl_handler`, which is a likely bug/leak; overall this is the most architecture-heavy file in the set.

## `sources/bpf-next/drivers/media/radio/radio-tea5764.c`
- Purpose: I2C FM-radio driver for the NXP TEA5764, with power, tune, mono/stereo, and mute control.
- Key symbols/config: `tea5764_regs` mirrors the chip register map, `tea5764_i2c_read()/write()` marshal the packed register structs, `tea5764_power_up()/power_down()`, `tea5764_tune()`, and `tea5764_set_audout_mode()` implement the core policy; module params `use_xtal` and `radio_nr`.
- Dependencies/integration: I2C client driver with V4L2 radio/control plumbing; no RDS userspace interface despite register definitions and TODO comments.
- Risks/study notes: `vidioc_s_frequency()` treats `frequency == 0` as a legacy power-down request and returns `-EINVAL` after doing it, which is intentionally non-compliant; register access is stateful and depends on cached `radio->regs`, so read-before-use patterns matter.

## `sources/bpf-next/drivers/media/radio/radio-tea5777.c`
- Purpose: reusable V4L2/helper implementation for TEA5777 AM/FM tuner chips; board drivers only provide low-level register read/write ops.
- Key symbols/config: `radio_tea5777_set_freq()` converts V4L2 frequency units into FM/AM PLL fields, `radio_tea5777_update_read_reg()` handles deferred reads and `write_before_read` quirks, `vidioc_s_hw_freq_seek()` implements bounded hardware seek, and `radio_tea5777_init()/exit()` own the `video_device`.
- Dependencies/integration: depends on `radio-tea5777.h`, V4L2 fh/ioctl/control APIs, and board-supplied `struct radio_tea5777_ops`.
- Risks/study notes: seek support rejects `wrap_around`; readback cache invalidation (`tea->read_reg = -1`) is central to understanding status freshness; naming still uses some `tea575x_*` identifiers even though this is TEA5777 code.

## `sources/bpf-next/drivers/media/radio/radio-tea5777.h`
- Purpose: public interface for the TEA5777 helper layer.
- Key symbols/config: `struct radio_tea5777_ops` defines the only transport hooks (`write_reg`, `read_reg`); `struct radio_tea5777` stores band/frequency/audmode state, seek bounds, cached register images, embedded V4L2 objects, and quirk flags like `write_before_read`.
- Dependencies/integration: included by helper users such as `radio-shark2.c`; the helper owns the `video_device`, controls, and common V4L2 behavior around this state.
- Risks/study notes: the header exposes mutable internal state directly, so board drivers are trusted not to violate helper invariants; fixed-size `card` and `bus_info` arrays are part of the helper contract.

## `sources/bpf-next/drivers/media/radio/radio-terratec.c`
- Purpose: TerraTec ActiveRadio ISA driver layered on the `radio-isa` framework.
- Key symbols/config: `terratec_s_frequency()` computes a 25-bit shift sequence from the requested frequency plus 10.7 MHz IF, `terratec_s_mute_volume()` writes an 8-bit duplicated channel volume word, and fixed I/O port support is limited to `0x590`.
- Dependencies/integration: board-specific I/O sequencing plugs into `radio_isa_ops`; the framework supplies the generic V4L2-facing logic.
- Risks/study notes: comments explicitly admit the protocol is poorly understood; the frequency programming path is pure magic-number bit-banging, so this file is best read as preserved reverse-engineering rather than maintainable algorithmic code.

## `sources/bpf-next/drivers/media/radio/radio-timb.c`
- Purpose: Timberdale platform wrapper that exposes a radio `video_device` while delegating tuner and DSP functionality to two I2C V4L2 subdevices.
- Key symbols/config: `struct timbradio` holds platform data plus `sd_tuner`/`sd_dsp`; all tuner ioctls are simple `v4l2_subdev_call()` forwards; `v4l2_dev.ctrl_handler` is borrowed from the DSP subdevice.
- Dependencies/integration: requires `struct timb_radio_platform_data`, I2C adapter lookup, `v4l2_i2c_new_subdev_board()`, and a platform device.
- Risks/study notes: this file has almost no radio logic of its own, so behavior depends on the attached tuner/DSP subdrivers; probe fails if either subdevice is absent, with no fallback or partial registration.

## `sources/bpf-next/drivers/media/radio/radio-trust.c`
- Purpose: Trust FM Radio ISA driver using raw port I/O plus a software-bit-banged I2C bus to control tuner and audio chips.
- Key symbols/config: `write_i2c()` emits start/data/ack/stop cycles over `TR_SET_*`/`TR_CLR_*` macros, `trust_s_frequency()` programs the TSA6060T, `trust_s_mute_volume()` and `trust_s_ctrl()` control TDA7318 volume/bass/treble, `trust_initialize()` adds extra V4L2 controls.
- Dependencies/integration: built on `radio-isa`; board-specific code adds bass and treble controls on top of the framework’s normal mute/volume/stereo/frequency handling.
- Risks/study notes: the bit-banged I2C path never checks ACK data; signal detection is a crude 100-sample OR loop; this is a good example where audio-processing features live beside the tuner rather than in a separate mixer driver.

## `sources/bpf-next/drivers/media/radio/radio-typhoon.c`
- Purpose: ISA driver for the Typhoon/EcoRadio card, with very limited speaker-volume control and fake mute behavior.
- Key symbols/config: `typhoon_s_frequency()` uses a polynomial approximation of the card’s nonlinear tuning curve, `typhoon_s_mute_volume()` maps V4L2 volume to 2 hardware bits and retunes to `mutefreq` when “muted”; module params `io[]`, `radio_nr[]`, and `mutefreq`.
- Dependencies/integration: plugs into `radio-isa`; hardware interface is just a few direct port writes.
- Risks/study notes: there is no real mute line, so muting changes frequency as well as volume; only 4 volume levels exist; init rejects `mutefreq` outside 87–108 MHz, making that parameter part of correct device semantics.

## `sources/bpf-next/drivers/media/radio/radio-zoltrix.c`
- Purpose: Zoltrix Radio Plus ISA driver with explicit support for stereo forcing/detection and signal heuristics.
- Key symbols/config: `zoltrix_s_frequency()` shifts a 45-step serialized bitmask containing the tuned frequency and stereo flag, `zoltrix_s_mute_volume()` maintains cached volume/mute state, `zoltrix_g_rxsubchans()` and `zoltrix_g_signal()` infer status from repeated port reads and magic byte values.
- Dependencies/integration: uses `radio-isa` for generic V4L2 handling; board logic is direct I/O plus sleeps/delays.
- Risks/study notes: the file comments already call out unreliable signal reads; stereo changes force a full retune; this is another reverse-engineered legacy protocol where magic values dominate.

## `sources/bpf-next/drivers/media/radio/saa7706h.c`
- Purpose: V4L2 I2C subdevice driver for the Philips SAA7706H car-radio DSP, exposing only a mute control and a hardcoded unmute initialization sequence.
- Key symbols/config: `saa7706h_set_reg16()/set_reg24()` abstract 16/24-bit register writes, `saa7706h_unmute()` programs a long register script touching DSP, clock, routing, and gain blocks, `SUPPORTED_DSP1_ROM_VER` validates one ROM revision.
- Dependencies/integration: intended as a subdevice, likely paired with a separate tuner frontend such as `radio-timb.c`; uses `v4l2_i2c_subdev_init()` and a small control handler.
- Risks/study notes: probe only checks `I2C_FUNC_SMBUS_BYTE_DATA` even though the driver performs raw multi-byte I2C transfers; most hardware behavior is encoded as opaque constants, so safe modification requires a datasheet or known-good script source.

## `sources/bpf-next/drivers/media/radio/si470x/Kconfig`
- Purpose: build-time configuration for the Si470x radio stack.
- Key symbols/config: `RADIO_SI470X` enables the common core, `USB_SI470X` and `I2C_SI470X` select the transport-specific drivers with the expected module names (`radio-si470x-common`, `radio-usb-si470x`, `radio-i2c-si470x`).
- Dependencies/integration: USB variant depends on `USB && RADIO_SI470X`; I2C variant depends on `I2C && RADIO_SI470X`; help text documents supported USB IDs and the dependency on ALSA USB audio for actual sound.
- Risks/study notes: band/region behavior is runtime/module-parameter driven, not Kconfig-driven; this file is the user-facing entry point for the shared/common vs transport split.

## `sources/bpf-next/drivers/media/radio/si470x/Makefile`
- Purpose: ties Kconfig selections to the three Si470x object files.
- Key symbols/config: `CONFIG_RADIO_SI470X` builds `radio-si470x-common.o`, while `CONFIG_USB_SI470X` and `CONFIG_I2C_SI470X` add the USB and I2C frontends.
- Dependencies/integration: reflects the architecture directly: one shared core plus two transport backends.
- Risks/study notes: no unusual build logic; if behavior differs across transports, look in the backend files rather than here.

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-common.c`
- Purpose: shared Si470x radio logic used by both USB and I2C backends: frequency math, power up/down, hardware seek, V4L2 ioctls/controls, and RDS read/poll paths.
- Key symbols/config: module params `space`, `de`, `tune_timeout`, `seek_timeout`; `bands[]` encodes three FM regions; `si470x_start()/stop()`, `si470x_set_freq()`, `si470x_set_seek()`, and `si470x_rds_on()` are the core transport-agnostic routines.
- Dependencies/integration: depends on `radio-si470x.h` for register layout and `struct si470x_device` callbacks (`get_register`, `set_register`, transport-specific open/release/querycap`); exports `si470x_set_freq`, `si470x_start`, `si470x_stop`, `si470x_ctrl_ops`, and `si470x_viddev_template`.
- Risks/study notes: tuning/seek completion uses a completion updated by backend interrupt paths; RDS producer/consumer indices are manipulated without explicit locking in this file; `si470x_set_chan()` silently returns 0 if the radio is not enabled/unmuted, so “successful” retunes can be dropped when powered down.

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-i2c.c`
- Purpose: I2C transport backend for Si470x devices, layering register I/O and IRQ-driven RDS collection under the shared common core.
- Key symbols/config: `si470x_get_register()/set_register()/get_all_registers()` map the chip’s wraparound register window onto I2C transfers; `si470x_i2c_interrupt()` handles STC completion and RDS block extraction; module params `radio_nr`, `rds_buf`, `max_rds_errors`.
- Dependencies/integration: uses the exported common-core helpers and templates, optional reset GPIO, threaded IRQs, and standard I2C driver registration with OF matching.
- Risks/study notes: assumes a valid IRQ is provided and uses it for both tune completion and RDS; suspend/resume only flips power state and does not visibly restore full config; buffer overflow handling deliberately drops oldest RDS data.

## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x-usb.c`
- Purpose: USB HID transport backend for Si470x reference-design radios, including register-report access, scratch-page version reads, LED control, and interrupt-URB-driven RDS/status updates.
- Key symbols/config: HID report IDs `1..23` define the transport ABI; `si470x_get_report()/set_report()` back the register operations; `si470x_int_in_callback()` consumes periodic status/RDS reports; `si470x_set_led_state()` and scratch-page version reads are USB-only extensions; module params `radio_nr`, `usb_timeout`, `rds_buf`, `max_rds_errors`.
- Dependencies/integration: reuses the common core, V4L2 templates, and USB interrupt/control transfers; probe includes a Raremono-vs-Si470x discriminator because one USB ID pair is shared.
- Risks/study notes: unlike the I2C path, the device is started in probe and open/release just manage V4L2 file handles, so lifetime/power behavior differs by transport; the interrupt callback updates shared register cache and RDS buffer asynchronously with minimal locking; LED/report protocol details are a useful source if firmware compatibility questions come up.
