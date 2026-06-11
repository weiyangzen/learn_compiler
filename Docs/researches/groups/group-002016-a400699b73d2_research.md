## `sources/bpf-next/drivers/input/joystick/adc-joystick.c`
- Purpose: generic ADC-backed joystick driver that exposes ADC channels as `EV_ABS` axes via the input subsystem, using either periodic polling or IIO callback buffers.
- Important symbols/config: `struct adc_joystick`, flexible `axes[]`, `adc_joystick_set_axes()` parses child firmware nodes with `reg`, `linux,code`, `abs-range`, optional `abs-fuzz`/`abs-flat`; `poll-interval` decides polling vs buffered mode.
- Dependencies/integration: depends on IIO consumer APIs, platform device/property APIs, and input core. OF match is `"adc-joystick"`. Buffered path requires equal channel storage size and only supports 8/16-bit samples.
- Risks/study notes: inversion is driven by reversed `abs-range`; buffered decode assumes all channels share storage width and only handles `storagebits <= 16`; `adc_joystick_invert()` is called with loop index `i` rather than axis code, so correctness depends on input core min/max lookup for that value matching expectations.

## `sources/bpf-next/drivers/input/joystick/adi.c`
- Purpose: Logitech ADI family driver for digital joysticks/gamepads on the legacy gameport, including dual-stream packet capture and per-device protocol decoding.
- Important symbols/config: `struct adi` stores decoded device capabilities (`buttons`, `axes10`, `axes8`, `hats`, `pad`, `id`, `length`); static tables map device IDs to names, axes, and key layouts; `adi_id_decode()` parses the identification packet and derives packet shape.
- Dependencies/integration: uses raw `gameport` timing/polling, input core, and per-device open/close callbacks to start/stop polling. Supports up to two devices per port through `struct adi_port`.
- Risks/study notes: highly timing-sensitive bit capture under disabled IRQs; several `printk` warnings indicate partial protocol support only; center/range calibration is derived from initial reads, so bad startup samples can skew `input_set_abs_params()`.

## `sources/bpf-next/drivers/input/joystick/amijoy.c`
- Purpose: Amiga-specific joystick driver reading joystick registers and a button bit from Amiga custom hardware on vertical blank IRQ.
- Important symbols/config: module param `map` (`amijoy[2]`) selects enabled ports; `amijoy_interrupt()` translates raw hardware bits into `ABS_X`, `ABS_Y`, and a trigger button.
- Dependencies/integration: depends on `asm/amigahw.h`, `asm/amigaints.h`, `IRQ_AMIGA_VERTB`, and direct `request_mem_region()` over Denise register addresses. Devices register as `BUS_AMIGA`.
- Risks/study notes: advertised key bits are `BTN_LEFT/BTN_MIDDLE/BTN_RIGHT`, but reporting uses `BTN_TRIGGER`; that mismatch is notable. IRQ lifetime is reference-counted with `amijoy_used`; init/exit also manage MMIO reservation manually.

## `sources/bpf-next/drivers/input/joystick/analog.c`
- Purpose: general analog joystick/gamepad driver for legacy gameports, supporting many feature combinations, cooked/raw reads, hats, and vendor-specific extensions.
- Important symbols/config: module param `map` populates `analog_options[]`; large bitmask feature model (`ANALOG_*`) drives axis/button/hats behavior; `analog_init_masks()` derives two logical devices from one port; `analog_parse_options()` accepts named presets like `auto`, `gamepad8`, `fullchf`.
- Dependencies/integration: uses `gameport` raw/cooked modes, polling, timing calibration (`analog_calibrate_timer()`), and input device registration per logical stick.
- Risks/study notes: many heuristics and `FIXME` comments, including use of `analog_options[0]` for all ports; protocol detection/calibration is timing-based and fragile; mask rewriting logic is dense and worth tracing carefully before modification.

## `sources/bpf-next/drivers/input/joystick/as5011.c`
- Purpose: I2C driver for Austria Microsystems AS5011 joystick chip with separate GPIO button IRQ and chip axis IRQ.
- Important symbols/config: register constants for control and threshold programming; `struct as5011_device`; `as5011_configure_chip()` soft-resets, configures power/mode, writes thresholds from `struct as5011_platform_data`, and primes IRQ behavior.
- Dependencies/integration: requires platform data, I2C adapter support for `I2C_FUNC_NOSTART | I2C_FUNC_PROTOCOL_MANGLING`, one GPIO button line, and one externally provided axis IRQ. Registers as a standard input joystick with `ABS_X/ABS_Y` and `BTN_JOYSTICK`.
- Risks/study notes: power-management TODO is explicit and unimplemented; IRQs are requested manually rather than devm-managed; probe hard-fails without platform data, so DT/ACPI-style self-description is not used in this code.

## `sources/bpf-next/drivers/input/joystick/cobra.c`
- Purpose: Creative Labs Blaster GamePad Cobra driver using gameport packet capture for up to two pads on one port.
- Important symbols/config: `cobra_read_packet()` reads 36-bit frames and rotates them until a sync pattern matches; `cobra_btn[]` defines button ordering; `exists` bitmask tracks which subdevices are present.
- Dependencies/integration: raw `gameport` polling with input device registration per detected pad. Reports digital axes `ABS_X/ABS_Y` and a fixed button set.
- Risks/study notes: heavy dependence on exact framing and strobe timing; code explicitly rejects devices with the “Ext bit” set and only logs an ID warning; partial failure handling unregisters already-created child devices.

## `sources/bpf-next/drivers/input/joystick/db9.c`
- Purpose: parport-based driver for many DB9-era controllers and adapters: Atari/Amiga-style sticks, Sega Genesis pads, Saturn pads, CD32 pads, and variants.
- Important symbols/config: module params `dev`, `dev2`, `dev3` select `<parport#,type>`; `db9_modes[]` describes button/axis count, number of logical pads, and whether bidirectional mode is required; `db9_timer()` contains per-mode polling logic.
- Dependencies/integration: uses parport exclusive registration, timer-driven polling, and input devices per exposed pad. Saturn handling has dedicated packet read/report helpers with digital and analog subformats.
- Risks/study notes: protocol surface is large and multiplexed through one timer callback; Saturn path is the most complex and uses several type-specific wire formats; module init rejects underspecified params early, but runtime behavior still depends on correct electrical mode selection.

## `sources/bpf-next/drivers/input/joystick/fsia6b.c`
- Purpose: serio driver for FlySky FS-iA6B iBus RC receiver, exposing 14 RC channels as absolute axes plus optional synthetic switch buttons.
- Important symbols/config: `switch_config` string parameter must be 14 chars of `'0'..'3'`; small state machine `SYNC/COLLECT/PROCESS` reconstructs 16-bit channel words from serial bytes; `fsia6b_axes[]` maps channels to `ABS_*`.
- Dependencies/integration: attaches to `SERIO_RS232` with `SERIO_FSIA6B`, uses interrupt-driven byte ingestion, then reports axes and generated `BTN_0+N` switch states.
- Risks/study notes: no visible validation that `switch_config` has length 14 before indexing in IRQ/probe paths; switch-state thresholds are hardcoded to `>1900` and `<1100`; packet parser trusts the fixed `0x4020` sync word and a strict 14-channel frame.

## `sources/bpf-next/drivers/input/joystick/gamecon.c`
- Purpose: broad parport console-controller driver covering NES/SNES/SNES mouse, N64, MultiSystem, PSX, and DDR pads, with optional N64 rumble support.
- Important symbols/config: module params `map`, `map2`, `map3` describe `<parport#,pad1..pad5>`; `enum gc_type` drives pad setup; protocol-specific helpers handle N64, NES/SNES, multisystem, and PSX. `gc_setup_pad()` tailors capabilities per slot.
- Dependencies/integration: exclusive parport device, timer-driven multiplexed polling, input devices per configured slot, `input_ff_create_memless()` for N64 rumble.
- Risks/study notes: N64 timing comments are strict and influence polling order; multiple protocols share one port and one timer, so regression risk is cross-protocol; PSX and N64 transport code manipulates port lines directly and is sensitive to delays and interrupt timing.

## `sources/bpf-next/drivers/input/joystick/gf2k.c`
- Purpose: Genius Flight 2000 family gameport driver that switches devices into digital mode and decodes packed triplet-based reports.
- Important symbols/config: device tables (`gf2k_names`, `gf2k_axes`, `gf2k_hats`, `gf2k_joys`, `gf2k_pads`, `gf2k_lens`); trigger sequences `gf2k_seq_reset` and `gf2k_seq_digital`; `gf2k_get_bits()`/`GB()` extract fields from captured triplets.
- Dependencies/integration: raw gameport, polling, input device with axis/button capabilities inferred from decoded device ID.
- Risks/study notes: `#ifdef RESET_WORKS` is disabled and code forcibly assigns `gf2k->id = 6`, which is a visible correctness risk; protocol detection and init are timing-heavy; calibration uses a first live sample to derive axis ranges.

## `sources/bpf-next/drivers/input/joystick/grip.c`
- Purpose: driver for Gravis/Kensington GrIP protocol devices, supporting multiple wire protocols/modes (`GPP`, `BD`, `XT`, `DC`) and up to two devices per port.
- Important symbols/config: mode-specific button/axis tables (`grip_btn_*`, `grip_abs_*`), `grip_gpp_read_packet()`, `grip_xt_read_packet()`, and `grip_poll()` which decodes per-mode packet formats.
- Dependencies/integration: raw gameport polling, input devices per detected half-port, per-mode range setup based on central/analog axis counts (`grip_cen`, `grip_anx`).
- Risks/study notes: connect-time mode detection is heuristic and packet-based; `grip_poll()` increments `reads` per device, not per poll cycle; mode tables encode a lot of behavior implicitly and are the first place to inspect for layout changes.

## `sources/bpf-next/drivers/input/joystick/grip_mp.c`
- Purpose: Gravis Grip Multiport hub driver for up to four attached digital pads/joysticks behind one gameport multiport.
- Important symbols/config: `mp_io()` implements the low-level framed packet exchange and optional outbound command transmission; `multiport_init()` sends the long magic init sequence; `grip_port` stores per-slot mode/state and `register_slot()` creates input devices on demand.
- Dependencies/integration: raw gameport polling, slot discovery/reset handling, dynamic child device registration, timerless polling via gameport poll handler.
- Risks/study notes: `grip->port[i]` is dereferenced throughout but this file does not show allocation of those `grip_port` objects, making initialization of `port[]` a critical study point; packet/parity logic is intricate and very timing-sensitive; slot hotplug/remove is emulated by protocol resets rather than a separate bus model.

## `sources/bpf-next/drivers/input/joystick/guillemot.c`
- Purpose: gameport driver for Guillemot digital pads using a 17-byte framed packet.
- Important symbols/config: `guillemot_type[]` currently exposes one known type (`0x00`, “Guillemot Pad”); `guillemot_read_packet()` captures bits into bytes; `guillemot_poll()` validates `0x55 ... 0xaa` framing and reports axes/buttons/hat.
- Dependencies/integration: raw gameport polling with one input device per port and static capability description from the detected type table.
- Risks/study notes: visible support is narrow because only one type table entry exists; disconnect log prints `"Failed %d reads out of %d"` with `reads`/`bads` order that looks suspicious; protocol rejection is strict on packet size and sentinels.

## `sources/bpf-next/drivers/input/joystick/iforce/Kconfig`
- Purpose: Kconfig entries for the I-Force force-feedback joystick/wheel stack.
- Important symbols/config: `JOYSTICK_IFORCE` is the core tristate; `JOYSTICK_IFORCE_USB` and `JOYSTICK_IFORCE_232` gate transport-specific modules on `USB` and `SERIO`.
- Dependencies/integration: core depends on `INPUT && INPUT_JOYSTICK`; subdrivers depend on the core symbol plus transport subsystem support.
- Risks/study notes: help text explicitly requires selecting at least one transport suboption; serial mode references `inputattach`, indicating userspace setup is part of deployment.

## `sources/bpf-next/drivers/input/joystick/iforce/Makefile`
- Purpose: build wiring for the I-Force driver family.
- Important symbols/config: `iforce-y := iforce-ff.o iforce-main.o iforce-packets.o` builds the common core into `iforce.o`; `iforce-serio.o` and `iforce-usb.o` are separately enabled by their config symbols.
- Dependencies/integration: the core object is always built when `CONFIG_JOYSTICK_IFORCE` is set; transport drivers layer on top rather than being compiled into the core list.
- Risks/study notes: this split matches the `iforce_xport_ops` abstraction in the C code and is the main dependency map for navigating the subsystem.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-ff.c`
- Purpose: force-feedback effect construction/upload logic for I-Force devices, including constant, periodic, and condition effects.
- Important symbols/config: modifier builders (`make_magnitude_modifier`, `make_period_modifier`, `make_envelope_modifier`, `make_condition_modifier`); change detectors (`need_*`); `make_core()` emits the common effect packet; public upload functions map Linux `ff_effect` structures to device memory/resources.
- Dependencies/integration: depends on `iforce_send_packet()`, core effect/resource bookkeeping in `struct iforce_core_effect`, and the input FF API types.
- Risks/study notes: manual scaling/packing is device-specific and nontrivial; comment in `make_condition_modifier()` explicitly warns about sign-extension assumptions on arithmetic right shift; `iforce_upload_condition()` only maps `FF_SPRING` and `FF_DAMPER` even though comments mention more condition-style effects.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-main.c`
- Purpose: core device initialization, capability setup, and FF lifecycle glue shared by USB and serial I-Force transports.
- Important symbols/config: static `iforce_device[]` table maps vendor/product IDs to button/axis/FF layouts; `iforce_upload_effect()`, `iforce_erase_effect()`, `iforce_playback()`, `iforce_set_gain()`, `iforce_set_autocenter()` connect the input FF API to device commands; `iforce_init_device()` queries device info packets and registers the input device.
- Dependencies/integration: called by transport-specific probe/connect code after `xport_ops` is set; uses waitqueue/spinlock/mutex initialized here and shared with packet/xmit code.
- Risks/study notes: transport readiness is determined by repeatedly querying ID packet `'O'`; effect ownership/update flags are bit-level state machines and central to concurrency; axes `ABS_X/Y/WHEEL` are also marked in `ffbit`, which is specific to force-feedback axis selection semantics.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-packets.c`
- Purpose: packet TX queueing and RX decoding for the I-Force protocol.
- Important symbols/config: `iforce_send_packet()` appends framed commands into a circular transmit buffer and kicks transport `xmit`; `iforce_process_packet()` decodes packet IDs `0x01`, `0x02`, `0x03`; `mark_core_as_ready()` clears the “update in progress” state when the device acknowledges modifier addresses.
- Dependencies/integration: shared by both transports; uses `iforce_xport_ops`, circular buffer macros, and device-specific button/hat tables from `iforce->type`.
- Risks/study notes: transmit queue returns `-1` on buffer exhaustion rather than a standard errno; second-hat decoding reuses leftover button bits and is implicit; status packet handling both reports `BTN_DEAD` and tracks FF status transitions.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-serio.c`
- Purpose: RS232 transport for I-Force devices over the serio layer.
- Important symbols/config: `struct iforce_serio` wraps `struct iforce` plus parser state; `iforce_serio_xmit()` serializes queued packets with `0x2b` framing and checksum; `iforce_serio_irq()` reconstructs inbound packets and either satisfies a pending query response or forwards data to `iforce_process_packet()`.
- Dependencies/integration: plugs into serio with `SERIO_IFORCE`, supplies `iforce_xport_ops`, then calls `iforce_init_device()`.
- Risks/study notes: parser never visibly validates the final checksum byte; write path assumes synchronous `serio_write()` progress and manages reentry with `IFORCE_XMIT_RUNNING/AGAIN`; `stop_io()` is a TODO.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-usb.c`
- Purpose: USB transport for I-Force devices using interrupt URBs for input and output plus vendor control transfers for ID queries.
- Important symbols/config: `struct iforce_usb`; `__iforce_usb_xmit()` drains one queued packet into the OUT interrupt URB; `iforce_usb_irq()` handles inbound reports; `iforce_usb_get_id()` uses `usb_control_msg()` keyed by the query ID.
- Dependencies/integration: requires two interrupt endpoints; supplies USB `iforce_xport_ops`; probe allocates URBs, fills them, then delegates to `iforce_init_device()`.
- Risks/study notes: endpoint order is assumed (`endpoint[0]` IN, `endpoint[1]` OUT) rather than searched by address/type; transport keeps `IFORCE_XMIT_RUNNING` set until OUT URB completion, so completion ordering matters; teardown relies on `input_unregister_device()` before freeing URBs.

## `sources/bpf-next/drivers/input/joystick/iforce/iforce.h`
- Purpose: shared declarations, constants, and transport abstraction for the I-Force subsystem.
- Important symbols/config: protocol command constants (`FF_CMD_*`), effect/resource flag bits, `struct iforce_core_effect`, `struct iforce_device`, `struct iforce_xport_ops`, `struct iforce`; helper macros `HI`, `LO`, `HIFIX80`, `XMIT_INC`.
- Dependencies/integration: included by all I-Force implementation files; exports public helper prototypes and transport driver externs.
- Risks/study notes: `TIME_SCALE(a)` is currently identity, so any device-specific time scaling would need to be centralized here; only `FF_MOD1/2` resources are modeled, which constrains effect representation.

## `sources/bpf-next/drivers/input/joystick/interact.c`
- Purpose: gameport driver for InterAct digital controllers such as HammerHead/FX and ProPad 8.
- Important symbols/config: `interact_type[]` table maps IDs to axis/button layouts and packet lengths; `interact_read_packet()` captures three serial bitstreams in parallel; `interact_poll()` decodes mode-specific axis/button fields.
- Dependencies/integration: raw gameport polling, one input device per port, fixed vendor ID `GAMEPORT_ID_VENDOR_INTERACT`.
- Risks/study notes: connect validates two high bytes from the 32-bit discovery packet before trusting `data[2] >> 16` as the type ID; packet decoding is layout-specific and left-shifts data to normalize shorter packets.

## `sources/bpf-next/drivers/input/joystick/joydump.c`
- Purpose: diagnostic module that dumps raw or cooked gameport activity to the kernel log instead of acting like a normal controller driver.
- Important symbols/config: `struct joydump { time, data; }`; `joydump_connect()` attempts raw mode first, falls back to cooked mode, logs results, and in raw mode records up to `BUF_SIZE` edge transitions with timestamps.
- Dependencies/integration: gameport open/read/trigger APIs and `printk` logging; disconnect only closes the port.
- Risks/study notes: this is intentionally intrusive and log-heavy; raw capture uses disabled IRQs and busy-waits; useful as protocol reverse-engineering scaffolding rather than end-user input support.

## `sources/bpf-next/drivers/input/joystick/magellan.c`
- Purpose: serio driver for LogiCad3D Magellan / SpaceMouse 6DOF controllers using ASCII-like nibble-encoded packets.
- Important symbols/config: `magellan_crunch_nibbles()` validates upper-nibble encoding before stripping it; `magellan_process_packet()` handles `'d'` axis packets and `'k'` button packets terminated by `'\r'`.
- Dependencies/integration: attaches to `SERIO_RS232` with `SERIO_MAGELLAN`, registers one input device exposing 6 absolute axes and 9 buttons.
- Risks/study notes: parser trusts carriage-return framing and silently drops malformed-length packets; axis range is hardcoded to `-360..360` although raw values are reconstructed from 16-bit fields minus `32768`.

## `sources/bpf-next/drivers/input/joystick/maplecontrol.c`
- Purpose: Dreamcast Maple bus controller driver exposing controller buttons, hats, triggers, and analog sticks.
- Important symbols/config: `dc_pad_callback()` decodes the Maple reply payload from `recvbuf`; `probe_maple_controller()` inspects `function_data[0]` bitfields to decide which keys/axes to expose.
- Dependencies/integration: Maple bus APIs (`maple_getcond_callback`, `maple_driver_register`), one input device per Maple controller function, device-private `struct dc_pad`.
- Risks/study notes: callback decodes fixed byte offsets in the Maple response buffer; open/close only arm or disarm periodic Maple polling, so reporting cadence is bus-driven rather than input-poll-driven.

## `sources/bpf-next/drivers/input/joystick/n64joy.c`
- Purpose: platform driver for native N64 controllers using direct SI/PIF DMA interactions on N64 hardware.
- Important symbols/config: `PIF_RAM`/`SI_*` register constants; `struct joydata` overlays controller reply words with bitfields for buttons and signed stick axes; `n64joy_exec_pif()` performs outbound and inbound DMA sequences; `scandata` and `polldata` are fixed PIF command blocks.
- Dependencies/integration: requires MMIO resource for SI registers, cache maintenance helpers, and platform probing. Devices are discovered once at init and polled by a timer started on first open.
- Risks/study notes: no module exit/unload path by design; direct DMA/cache/register handling is architecture-specific and unforgiving; scan path assumes controllers are not hotpluggable and returns `-ENODEV` if none are found after printing the count.

## `sources/bpf-next/drivers/input/joystick/psxpad-spi.c`
- Purpose: SPI-connected PlayStation 1/2 joypad driver with optional rumble support when `CONFIG_JOYSTICK_PSXPAD_SPI_FF` is enabled.
- Important symbols/config: LSBFIRST protocol handled via `REVERSE_BIT`; fixed poll/config command buffers; `psxpad_spi_poll()` sends the poll frame, interprets digital (`0x82`) or analog (`0xCE`) replies, and reports buttons/sticks. FF path uses memless `FF_RUMBLE`.
- Dependencies/integration: SPI core, input polling API, runtime PM. Probe forces `SPI_MODE_3`, 8-bit words, and mutates controller `min_speed_hz/max_speed_hz` to 125 kHz before `spi_setup()`.
- Risks/study notes: per-poll call to `psxpad_control_motor()` re-enters config mode every cycle when FF is compiled in, which is expensive and worth scrutinizing; driver does not appear to call `spi_set_drvdata()`, yet suspend retrieves data with `spi_get_drvdata()`; reply handling only covers two known response modes.

## `sources/bpf-next/drivers/input/joystick/pxrc.c`
- Purpose: USB input driver for the Phoenix RC Flight Controller Adapter.
- Important symbols/config: single interrupt URB path `pxrc_usb_irq()` decodes 8-byte reports into six axes plus `ABS_MISC` and one `BTN_A`; `pxrc_open()/close()` submit/kill the URB and track `is_open` under `pm_mutex`.
- Dependencies/integration: USB interrupt endpoint discovery via `usb_find_common_endpoints()`, devm-managed allocations, input core, and suspend/resume/reset callbacks.
- Risks/study notes: report format is assumed to be exactly 8 bytes; resources are mostly devm-managed and disconnect is intentionally empty; open returns `-EIO` on any URB submit failure, hiding lower-level status detail.

## `sources/bpf-next/drivers/input/joystick/qwiic-joystick.c`
- Purpose: I2C polling driver for the SparkFun Qwiic Joystick breakout.
- Important symbols/config: reads firmware version from `QWIIC_JSK_REG_VERS`, live state from `QWIIC_JSK_REG_DATA`; `struct qwiic_data` packs big-endian 10-bit X/Y plus thumb button; fixed polling intervals 8/16/32 ms.
- Dependencies/integration: SMBus block-read support, input polling API, optional OF match `"sparkfun,qwiic-joystick"`.
- Risks/study notes: polling callback silently drops short reads; axis conversion right-shifts BE16 values by 6 to expose a 10-bit range; button is active-low (`!data.thumb`).

## `sources/bpf-next/drivers/input/joystick/sensehat-joystick.c`
- Purpose: platform driver for the Raspberry Pi Sense HAT joystick, reported as five key events.
- Important symbols/config: `keymap[]` maps hardware bits to `BTN_DPAD_*` and `BTN_SELECT`; IRQ thread `sensehat_joystick_report()` reads `JOYSTICK_SMB_REG` through a parent-provided `regmap`, computes changed bits, and reports only transitions.
- Dependencies/integration: requires a parent device exposing a `regmap`, one platform IRQ, and OF match `"raspberrypi,sensehat-joystick"`. Registers an `EV_KEY|EV_REP` input device.
- Risks/study notes: state tracking is edge-based via `prev_states`; use of `bitmap_xor()`/`for_each_set_bit()` over scalar `unsigned long` is compact but worth checking carefully if key count changes; failed register reads return `IRQ_NONE`, not `IRQ_HANDLED`.
