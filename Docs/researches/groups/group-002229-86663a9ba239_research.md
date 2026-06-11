## `sources/bpf-next/drivers/media/radio/si470x/radio-si470x.h`
- Purpose: shared register map, device state, and common prototypes for the Si470x FM receiver driver family.
- Important symbols: `RADIO_REGISTER_NUM`, register indexes (`POWERCFG`, `CHANNEL`, `STATUSRSSI`, etc.), per-bit masks, `FREQ_MUL`, and `struct si470x_device`.
- Dependencies: Linux core APIs, V4L2 device/control/event headers, wait queues, mutexes, completions, and optional USB/I2C members behind `CONFIG_USB_SI470X` / `CONFIG_I2C_SI470X`.
- Integration role: this header is the ABI between bus-specific implementations and common radio/V4L2 logic via function pointers like `get_register`, `set_register`, `fops_open`, and `vidioc_querycap`.
- Risks: register semantics are encoded as raw bitmasks, so bus backends must preserve exact 16-bit packing and register ordering; the mixed USB/I2C layout makes lifetime and conditional compilation easy to get wrong.
- Study notes: `buffer` is explicitly “multiple of three”, hinting at packed RDS data handling elsewhere; `status_rssi_auto_update` suggests backend-specific polling/interrupt behavior differences.

## `sources/bpf-next/drivers/media/radio/si4713/Kconfig`
- Purpose: Kconfig surface for the Si4713 transmitter stack across USB wrapper, platform wrapper, and core I2C driver.
- Important symbols: `USB_SI4713`, `PLATFORM_SI4713`, `I2C_SI4713`; both wrappers `select I2C_SI4713`.
- Dependencies: `USB_SI4713` requires `USB && I2C && RADIO_SI4713`; `PLATFORM_SI4713` and `I2C_SI4713` depend on `I2C && RADIO_SI4713`.
- Integration role: establishes the build graph where the USB/platform frontends are thin shells over the common I2C/V4L2 subdevice implementation.
- Risks: `select I2C_SI4713` forces the core on, so any incompatibility or probe side effect in the core affects wrapper configs too.
- Study notes: the help text makes the layering explicit: the core module is the V4L2 radio interface for the chip, wrappers only adapt transport/environment.

## `sources/bpf-next/drivers/media/radio/si4713/Makefile`
- Purpose: binds Kconfig symbols to object/module outputs.
- Important symbols: `si4713.o`, `radio-usb-si4713.o`, `radio-platform-si4713.o`.
- Dependencies: directly mirrors `CONFIG_I2C_SI4713`, `CONFIG_USB_SI4713`, and `CONFIG_PLATFORM_SI4713`.
- Integration role: keeps the common chip logic separate from transport wrappers.
- Risks: none in logic, but naming matters for module packaging and user expectations from Kconfig help text.
- Study notes: the common core is always the `si4713.o` object, matching the architecture seen in source.

## `sources/bpf-next/drivers/media/radio/si4713/radio-platform-si4713.c`
- Purpose: platform-device V4L2 radio wrapper around an existing Si4713 I2C subdevice.
- Important symbols: `struct radio_si4713_device`, `radio_si4713_fops`, `radio_si4713_ioctl_ops`, `radio_si4713_pdriver_probe/remove`.
- Dependencies: V4L2 device/video/subdev APIs, `platform_data` carrying an `i2c_client *`, and `si4713.h` definitions.
- Integration role: registers a `video_device` with TX capabilities and forwards tuner/modulator ioctls to the subdevice through `v4l2_device_call_until_err`.
- Risks: `pdev->dev.platform_data` is mandatory and legacy; remove path expects `platform_get_drvdata(pdev)` to yield a `v4l2_device *`, but probe never stores one explicitly in this file, so that coupling depends on external V4L2/platform behavior.
- Study notes: locking is centralized at `radio_dev.lock`, but the comment says actual serialization is done in the subdevice too, so the wrapper is intentionally thin.

## `sources/bpf-next/drivers/media/radio/si4713/radio-usb-si4713.c`
- Purpose: USB transport shim that reverse-engineers a USB dev board into a synthetic I2C adapter plus V4L2 radio device.
- Important symbols: `struct si4713_usb_device`, startup `start_seq[]`, `command_table[]`, `si4713_transfer`, `usb_si4713_probe/disconnect`.
- Dependencies: USB control transfers, synthetic `i2c_adapter`/`i2c_algorithm`, V4L2 subdevice creation via `v4l2_i2c_new_subdev_board`, and chip constants from `si4713.h`.
- Integration role: translates USB HID-like control messages into the I2C command/response model expected by the core `si4713` driver, then exposes the resulting subdevice through a radio `video_device`.
- Risks: protocol is based on sniffed Windows traffic; `si4713_start_seq()` ignores intermediate failures and returns only the last command status; timeout behavior is deliberately stretched because the core I2C timing is too short for USB.
- Study notes: this file is effectively a bus emulator; `si4713_i2c_read()` may zero `data[0]` and return success on timeout so the core sees CTS unset rather than a transport error.

## `sources/bpf-next/drivers/media/radio/si4713/si4713.c`
- Purpose: core Si4713 I2C/V4L2 subdevice driver implementing power, tuning, RDS, and property/control management.
- Important symbols: command helpers (`si4713_send_command`, `si4713_read_property`, `si4713_write_property`), TX ops (`si4713_tx_tune_freq/power/measure/status`), control handler `si4713_s_ctrl`, and probe/remove.
- Dependencies: I2C transfers, V4L2 subdev/tuner/control APIs, optional IRQ completion path, regulators, reset GPIO, and platform-device creation for wrapper mode.
- Integration role: this is the real chip driver; both platform and USB wrappers reuse it by exposing/embedding the chip as a V4L2 subdevice.
- Risks: control application is clustered and stateful, so ordering matters; power sequencing enables `vdd` then `vio` but error unwinding is asymmetric; the hardcoded `v4l2_ctrl_cluster(29, &sdev->mute)` is brittle if controls change.
- Study notes: frequency conversion is explicit (`si4713_to_v4l2`, `v4l2_to_si4713`); IRQ-less systems fall back to polling with longer sleeps, including a USB-specific polling comment inside `si4713_wait_stc()`.

## `sources/bpf-next/drivers/media/radio/si4713/si4713.h`
- Purpose: shared command/property constants and private state definition for the Si4713 core and wrappers.
- Important symbols: command IDs (`SI4713_CMD_*`), property IDs (`SI4713_TX_*`), timeout constants, device limits, and `struct si4713_device`.
- Dependencies: V4L2 subdevice/control types, regulator/GPIO handles, and platform data from `linux/platform_data/media/si4713.h`.
- Integration role: centralizes the chip command ABI and the large clustered control layout used by `si4713.c`.
- Risks: this header mixes protocol constants, hardware limits, and runtime struct layout, so changes ripple widely; control cluster ordering matters because the implementation depends on walking `ctrl->cluster[]`.
- Study notes: `POWER_UP/DOWN` here are control-facing booleans, while `POWER_ON/OFF` are local in the C file; the distinction is semantic rather than numeric.

## `sources/bpf-next/drivers/media/radio/tea575x.c`
- Purpose: common low-level/V4L2 support for TEA5757/5759 AM/FM tuner chips used by multiple board drivers.
- Important symbols: TEA575x bitfield macros, `bands[]`, low-level I/O (`snd_tea575x_write/read`), frequency conversion helpers, hw seek, and public init/exit APIs.
- Dependencies: board-provided `struct snd_tea575x` ops from `media/drv-intf/tea575x.h`, V4L2 video/control APIs, and raw I/O timing (`udelay`, `schedule_timeout_interruptible`).
- Integration role: acts as a reusable library-style driver layer; board-specific drivers provide pin toggling and metadata, then call exported init/set/seek helpers.
- Risks: timing-sensitive bit-banging and readback assumptions can fail on marginal hardware; seek logic depends on readable hardware state and explicitly disables `VIDIOC_S_HW_FREQ_SEEK` when unavailable.
- Study notes: the code supports FM, Japanese FM, and AM through band-specific crystal-offset math; mute is implemented by rewriting the tuner word rather than a separate audio path.

## `sources/bpf-next/drivers/media/radio/tef6862.c`
- Purpose: minimal I2C V4L2 subdevice driver for the Philips TEF6862 FM tuner.
- Important symbols: `struct tef6862_state`, `tef6862_s/g_frequency`, `tef6862_g_tuner`, and the preset-mode PLL write sequence.
- Dependencies: I2C master send/recv, V4L2 subdevice tuner ops.
- Integration role: exposes a simple FM-only tuner subdevice with software-cached frequency state and instantaneous signal strength reads.
- Risks: no register-level verification beyond I2C transfer length; only preset tuning mode is used; mono/stereo reporting is mostly fixed rather than decoded.
- Study notes: PLL calculation is `1964 + ((freq - low) * 20) / FREQ_MUL`; probe only checks `I2C_FUNC_SMBUS_BYTE_DATA`, although actual I2C send/recv are used later.

## `sources/bpf-next/drivers/media/rc/Kconfig`
- Purpose: top-level configuration menu for remote-control core, decoders, and device drivers.
- Important symbols: `RC_CORE`, `BPF_LIRC_MODE2`, `LIRC`, `RC_DECODERS`, `RC_DEVICES`, plus many individual decoder/device options.
- Dependencies: strong gating by `INPUT`, `USB`, `OF`, `GPIOLIB`, `LIRC`, `PWM`, architecture symbols, and `COMPILE_TEST`.
- Integration role: defines the feature matrix for rc-core, raw IR decoder modules, LIRC character-device support, BPF hooks, and hardware backends.
- Risks: `BPF_LIRC_MODE2` is deliberately restricted to `RC_CORE=y` and `LIRC`, so module/builtin combinations matter; many drivers compile under `COMPILE_TEST` without runtime guarantees.
- Study notes: this file cleanly separates protocol decoders from physical receivers/transmitters, matching the rc-core architecture.

## `sources/bpf-next/drivers/media/rc/Makefile`
- Purpose: build manifest for rc-core, decoders, and device drivers.
- Important symbols: `rc-core-y`, optional `lirc_dev.o`, `bpf-lirc.o`, and per-driver `obj-$(CONFIG_...)` mappings.
- Dependencies: mirrors Kconfig precisely; `img-ir/` is built as a subdirectory object.
- Integration role: composes rc-core from common objects, then layers protocol decoders and hardware drivers as separate modules/objects.
- Risks: ordering comments matter for maintainability only; build composition is straightforward.
- Study notes: `bpf-lirc.o` is linked into `rc-core.o` only under `CONFIG_BPF_LIRC_MODE2`, not as a standalone module.

## `sources/bpf-next/drivers/media/rc/ati_remote.c`
- Purpose: USB RF remote driver for ATI/X10-family receivers, combining rc-core scancode handling with optional mouse emulation.
- Important symbols: module params (`channel_mask`, `repeat_filter`, `repeat_delay`, `mouse`), `ati_remote_tbl[]`, shared open/close refcounting, URB init/send logic, and input report path.
- Dependencies: USB interrupt URBs, rc-core, input subsystem, model-specific keymap selection from USB descriptors.
- Integration role: registers an `rc_dev` for non-mouse buttons and optionally a separate `input_dev` for pointer/mouse-button behavior from the same hardware stream.
- Risks: repeat suppression is custom and intentionally bypasses rc-core repeat logic; protocol parsing relies on checksum/channel packing assumptions; dual-user open refcount (`rc` plus `input`) must stay balanced.
- Study notes: scancodes `>= 0x70` are dynamically interpreted as either scrollwheel or mouse depending on keymap content, which is a notable behavior pivot.

## `sources/bpf-next/drivers/media/rc/bpf-lirc.c`
- Purpose: rc-core attachment point for `BPF_PROG_TYPE_LIRC_MODE2` programs on raw IR devices.
- Important symbols: helper funcs `bpf_rc_repeat`, `bpf_rc_keydown`, `bpf_rc_pointer_rel`; verifier ops; attach/detach/query functions; `lirc_bpf_run`.
- Dependencies: BPF core APIs, rc-core internals (`rc-core-priv.h`), RCU, and `ir_raw_handler_lock`.
- Integration role: lets eBPF programs consume raw LIRC samples and emit rc-core events or relative pointer motion.
- Risks: only raw IR drivers are eligible; access model is intentionally tiny (`u32` context at offset 0); program arrays are managed manually and depend on lock/RCU discipline.
- Study notes: `trace_printk` is gated by token capability `CAP_PERFMON`; `lirc_bpf_free()` assumes the rc thread is already stopped, which is an important lifetime rule.

## `sources/bpf-next/drivers/media/rc/ene_ir.c`
- Purpose: PNP driver for ENE KB3926 CIR hardware with receive, optional learning mode, carrier reporting, and transmit support.
- Important symbols: register access helpers, hardware detection/buffer setup, RX/TX engine control, `ene_isr`, `ene_transmit`, and PM hooks.
- Dependencies: PNP resources, port I/O, IRQs, rc-core raw mode, completion/timer primitives, and hardware constants from `ene_ir.h`.
- Integration role: directly drives an EC-style CIR block, exposing either receiver-only or transceiver capabilities depending on firmware/hardware feature bits.
- Risks: extensive hardware variation handling; extra-buffer discovery must validate firmware-provided addresses/lengths; `txsim` can force TX paths on unsupported hardware and is explicitly marked dangerous.
- Study notes: receive path supports two fundamentally different inputs: normal CIR engine or “fan input” sampling; learning/carrier-detect mode flips which GPIO path is used.

## `sources/bpf-next/drivers/media/rc/ene_ir.h`
- Purpose: hardware register map, feature flags, debug macros, and private state for the ENE CIR driver.
- Important symbols: `ENE_FW1/ENE_FW2` bits, CIR config registers, fan-input sample format, hardware revision enums, and `struct ene_device`.
- Dependencies: spinlocks, completion, timer, rc-core-facing state stored in `struct ene_device`.
- Integration role: captures nearly all hardware ABI details used by `ene_ir.c`, including TX/RX state machines and buffer topology.
- Risks: many magic addresses and packed bit semantics; wrong interpretation breaks both ISR parsing and power/wakeup behavior.
- Study notes: `ENE_FW_SAMPLE_BUFFER` plus optional extra buffers define a firmware-owned ring, which explains the complicated pointer logic in the C file.

## `sources/bpf-next/drivers/media/rc/fintek-cir.c`
- Purpose: PNP driver for Fintek LPC SuperIO CIR receivers/transceivers.
- Important symbols: config-mode register access, hardware detection, command-size parser, RX packet processing, `fintek_cir_isr`, and probe/remove/PM.
- Dependencies: SuperIO config ports, port I/O, IRQs, rc-core raw APIs, and register definitions from `fintek-cir.h`.
- Integration role: bridges a Fintek-specific byte-stream/command protocol into rc-core raw pulse/space events and wake support.
- Risks: parser state machine must distinguish command traffic from raw IR bytes correctly; probe assumes specific endpoint/config behavior from SuperIO logical devices; TX capability is detected but not implemented in the visible file.
- Study notes: RX data is copied into a software buffer first, then parsed into raw events; wake support is managed through a separate ACPI logical device.

## `sources/bpf-next/drivers/media/rc/fintek-cir.h`
- Purpose: register definitions, debug helpers, protocol byte constants, and device state for the Fintek CIR driver.
- Important symbols: config-port constants, logical-device IDs, CIR register bits, RX/TX buffer constants, parser enums, and `struct fintek_dev`.
- Dependencies: spinlocks, ioctl header, rc-core-owned `struct rc_dev *`.
- Integration role: defines both SuperIO configuration space and runtime CIR stream framing used by `fintek-cir.c`.
- Risks: debug variable is declared `static int debug;` in the header and used by the C file, which makes the header tightly coupled to a single translation unit.
- Study notes: command framing (`BUF_COMMAND_HEADER`, `BUF_HW_CMD_HEADER`, `BUF_PULSE_BIT`) is “mceusb-like”, explaining the parser structure.

## `sources/bpf-next/drivers/media/rc/gpio-ir-recv.c`
- Purpose: generic GPIO-based raw IR receiver platform driver.
- Important symbols: `struct gpio_rc_dev`, edge IRQ handler, runtime PM/autosuspend support, and OF binding match `"gpio-ir-receiver"`.
- Dependencies: GPIO descriptors, IRQs, rc-core raw APIs, OF properties, runtime PM, and CPU latency QoS.
- Integration role: turns GPIO level changes into `ir_raw_event_store_edge()` samples for software decoding.
- Risks: interrupt latency is critical, hence the runtime-PM/QoS handling; wakeup and autosuspend behavior depend on DT properties and correct PM callbacks.
- Study notes: `linux,rc-map-name` and `linux,autosuspend-period` are the key configuration knobs visible here; map defaults to `RC_MAP_EMPTY`.

## `sources/bpf-next/drivers/media/rc/gpio-ir-tx.c`
- Purpose: generic GPIO bit-banging IR transmitter.
- Important symbols: `struct gpio_ir`, `gpio_ir_tx_modulated/unmodulated`, carrier/duty-cycle setters, and `tx_ir` callback.
- Dependencies: GPIO descriptors, rc-core raw TX APIs, high-resolution time helpers (`ktime`, `ndelay`, `udelay`, `mdelay`), OF match `"gpio-ir-tx"`.
- Integration role: provides a simple software transmitter backend for rc-core on any platform with a controllable GPIO.
- Risks: IRQs are disabled for the whole transmit operation; timing accuracy depends on CPU availability and busy-wait loops; PREEMPT_RT is excluded at Kconfig level for the paired driver.
- Study notes: carrier modulation is synthesized in software from `carrier` and `duty_cycle`; default is 38 kHz at 50%.

## `sources/bpf-next/drivers/media/rc/igorplugusb.c`
- Purpose: USB raw IR receiver driver for IgorPlug-USB firmware devices.
- Important symbols: control commands `SET_INFRABUFFER_EMPTY` / `GET_INFRACODE`, `igorplugusb_irdata`, control-URB callback, and polling timer.
- Dependencies: USB control transfers, rc-core raw receiver APIs, timer-driven re-request loop.
- Integration role: periodically asks the device for captured pulse/space buffers, converts 85 µs ticks into raw events, and feeds them to rc-core.
- Risks: device buffer holds only 36 pulses/spaces and may wrap; driver explicitly masks out several long protocols from `allowed_protocols`; timeout/polling cadence is fixed at 50 ms.
- Study notes: overflow handling uses `buf_in[2]` as a wrap offset and appends an artificial trailing space with `rc->timeout`.

## `sources/bpf-next/drivers/media/rc/iguanair.c`
- Purpose: USB IR transceiver driver for IguanaWorks devices with both RX and TX support.
- Important symbols: command set (`CMD_GET_VERSION`, `CMD_GET_BUFSIZE`, `CMD_GET_FEATURES`, `CMD_SEND`, receiver on/off), packet structs, RX URB path, TX carrier/mask logic.
- Dependencies: USB interrupt URBs, rc-core raw RX/TX APIs, completion-based command/response synchronization.
- Integration role: exposes a bidirectional rc-core device whose receive stream is device-formatted 7-byte packets and whose transmit path converts microsecond durations into carrier periods.
- Risks: initialization relies on a dummy `CMD_NOP` because cold boot drops the first packet; TX overflow is signaled asynchronously via a control response; firmware versions below `0x0205` are rejected.
- Study notes: carrier generation parameters are encoded as counts of 7-cycle and 4-cycle busy loops for a 24 MHz MCU, which is a hardware-specific TX ABI.

## `sources/bpf-next/drivers/media/rc/img-ir/Kconfig`
- Purpose: configuration menu for the ImgTec IR decoder core plus raw/hardware decode modes and per-protocol hardware decoders.
- Important symbols: `IR_IMG`, `IR_IMG_RAW`, `IR_IMG_HW`, and protocol toggles like `IR_IMG_NEC`, `IR_IMG_RC6`.
- Dependencies: `IR_IMG` depends on `RC_CORE` and `MIPS || COMPILE_TEST`; `IR_IMG_HW` is auto-selected unless raw-only is requested.
- Integration role: allows building the common ImgTec core with either raw edge forwarding, hardware decode, or both, plus selected protocol modules.
- Risks: raw mode is explicitly less reliable because timestamps are absent; hardware wake support exists only with hardware decode.
- Study notes: the Kconfig structure mirrors the split in the source tree between core setup and mode/protocol-specific handlers.

## `sources/bpf-next/drivers/media/rc/img-ir/Makefile`
- Purpose: object composition for the ImgTec IR driver family.
- Important symbols: `img-ir-y`, conditional additions for raw/hw/protocol objects, and final `img-ir.o`.
- Dependencies: directly keyed by `CONFIG_IR_IMG*`.
- Integration role: builds a single module/object from core plus whichever decode paths are enabled.
- Risks: none in logic; composition is conventional.
- Study notes: protocol objects are only added when hardware decode support is selected, matching Kconfig constraints.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-core.c`
- Purpose: common platform-driver core for the ImgTec IR block, delegating actual raw/hardware decode work to mode-specific helpers.
- Important symbols: `img_ir_isr`, `img_ir_setup`, `img_ir_probe/remove`, `img_ir_ident`, and PM ops.
- Dependencies: platform resources, MMIO, IRQs, clocks (`core` and `sys`), spinlock protection, and helper APIs from `img-ir.h` / mode-specific code.
- Integration role: owns resource acquisition, clock management, IRQ dispatch, and global setup; raw and hardware decode submodules plug into it via `img_ir_probe_raw/hw`, `img_ir_isr_raw/hw`, and setup/remove helpers.
- Risks: probe succeeds if either raw or hardware path initializes, so partial functionality is normal; sys clock must be enabled before register access and is treated as probe-fatal on failure.
- Study notes: IRQ flow clears status before filtering through the enable mask, then dispatches to raw or hardware handlers based on both IRQ bits and runtime mode enable state.
