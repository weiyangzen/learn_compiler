## `sources/bpf-next/drivers/media/rc/nuvoton-cir.h`
- Purpose: shared hardware definition header for the Nuvoton Super-I/O CIR driver; it centralizes device state, chip IDs, register offsets, bitfields, FIFO encoding, timing constants, and wakeup-related limits.
- Important symbols: `NVT_DRIVER_NAME`, `debug` plus `nvt_dbg*` macros, `enum nvt_chip_ver`, `struct nvt_chip`, and `struct nvt_dev` holding `rc_dev`, spinlock, RX buffer, config-register I/O ports, CIR/WAKE base addresses, IRQ, chip IDs, and carrier.
- Hardware/configuration model: most behavior is compile-time-selected via macros such as `CIR_IRCON_SAMPLE_PERIOD_SEL`, `CIR_FIFOCON_TX_TRIGGER_LEV`, `CIR_FIFOCON_RX_TRIGGER_LEV`, and `CIR_WAKE_FIFOCON_RX_TRIGGER_LEV`; comments explicitly mark these as future runtime options.
- Dependencies/integration: relies on `rc-core` concepts like `struct rc_dev`, `IR_DEFAULT_TIMEOUT`, and duration sampling assumptions; the corresponding `.c` driver will use these definitions to talk to both normal CIR and CIR wake blocks plus Super-I/O extended-function registers.
- Risks: many timing and FIFO thresholds are hard-coded, so behavior depends on one selected sample period; wake matching is constrained by `WAKEUP_MAX_SIZE`/`CIR_WAKE_FIFO_CMP_BYTES`; macros encode chip wiring assumptions (`CR_EFIR` vs `CR_EFIR2`, pin mux masks) that are board-specific.
- Study notes: focus on the two register banks (`CIR_*` and `CIR_WAKE_*`), the FIFO byte format (`BUF_PULSE_BIT`, `BUF_LEN_MASK`), and how `SAMPLE_PERIOD` is derived from the selected `CIR_IRCON_SAMPLE_PERIOD_SEL`.

## `sources/bpf-next/drivers/media/rc/pwm-ir-tx.c`
- Purpose: raw IR transmit-only `rc-core` driver that turns a Linux PWM device into an IR blaster.
- Important symbols: `struct pwm_ir` stores PWM handle, hrtimer/completion state, carrier/duty-cycle settings, and transmit buffer cursor; OF matches are `"pwm-ir-tx"` and `"nokia,n900-ir"`.
- TX paths: `pwm_ir_tx_sleep()` uses `pwm_apply_might_sleep()` plus `usleep_range()` for sleepable PWM providers; `pwm_ir_tx_atomic()` uses an `hrtimer` and `pwm_apply_atomic()` for tighter timing; `pwm_ir_timer()` advances pulse/space edges and catches up after latency spikes.
- Integration role: `pwm_ir_probe()` allocates `RC_DRIVER_IR_RAW_TX`, wires `tx_ir`, `s_tx_duty_cycle`, and `s_tx_carrier`, and chooses the atomic vs sleepable path based on `pwm_might_sleep()`.
- Dependencies: PWM framework, high-resolution timers, completion API, device tree matching, and `rc-core` raw TX callbacks.
- Risks: the atomic path stores `pwm_ir->state = &state` where `state` is a stack object in `pwm_ir_tx_atomic()`; correctness depends on the hrtimer/completion finishing before the function returns. Timing accuracy also degrades intentionally on sleeping PWM devices.

## `sources/bpf-next/drivers/media/rc/rc-core-priv.h`
- Purpose: private internal header for `rc-core` raw-event processing, decoder state, encoder helpers, and optional LIRC/BPF integration.
- Important symbols: `RC_DEV_MAX`, `MAX_IR_EVENT_SIZE`, `struct ir_raw_handler` (decoder/encoder plug-in interface), and `struct ir_raw_event_ctrl` (per-device raw FIFO, thread, timers, previous/current events, and protocol-specific decoder state machines).
- Decoder infrastructure: `ir_raw_event_ctrl` conditionally embeds state for NEC, RC5, RC6, Sony, JVC, Sanyo, Sharp, MCE keyboard, XMP, iMON, and RCMM based on Kconfig options.
- Helper APIs: margin tests (`geq_margin`, `eq_margin`), transition detection, duration reduction, event classification, and raw encoder helpers for Manchester, pulse-distance, and pulse-length formats.
- Integration role: this is the internal contract between `rc-main.c`, `rc-ir-raw.c`, protocol decoders/encoders, LIRC support, and optional BPF sample delivery.
- Risks: large feature surface is hidden behind build-time conditionals, so structure layout and behavior vary by config; helpers like `ir_raw_gen_pulse_space()` rely on callers managing buffer pointers and sizes correctly.
- Study notes: understand `struct ir_raw_handler` first, then `struct ir_raw_event_ctrl`; the conditional inline stubs under `CONFIG_LIRC` and `CONFIG_BPF_LIRC_MODE2` show how optional subsystems are isolated.

## `sources/bpf-next/drivers/media/rc/rc-ir-raw.c`
- Purpose: core raw IR event engine for enqueueing pulse/space samples, scheduling decode work, handling edge-derived timing, and providing generic raw encoders.
- Important symbols: global `ir_raw_handler_lock`, `ir_raw_client_list`, `ir_raw_handler_list`, `available_protocols`, and the worker thread `ir_raw_event_thread()`.
- Receive flow: drivers call `ir_raw_event_store*()` variants; events are pushed into `raw->kfifo`; `ir_raw_event_handle()` wakes a per-device kthread that runs registered decoders and forwards samples to `lirc_raw_event()`.
- Edge/timer handling: `ir_raw_event_store_edge()` converts transitions into durations; `ir_raw_event_store_with_timeout()` updates `last_event` and arms `edge_handle`; `ir_raw_edge_handle()` either synthesizes a timeout event or re-arms until the device timeout elapses.
- Encoding support: `ir_raw_gen_manchester()`, `ir_raw_gen_pd()`, `ir_raw_gen_pl()`, `ir_raw_encode_scancode()`, and `ir_raw_encode_carrier()` provide reusable protocol-encoder plumbing through registered handlers.
- Integration role: `ir_raw_event_prepare/register/unregister/free()` are called from `rc-main.c`; protocol modules register through `ir_raw_handler_register()`.
- Risks: `ir_raw_event_unregister()` comments that `raw` should be null-on-unlock for BPF callers, but this function does not null `dev->raw`; lifecycle safety depends on later teardown. Decoder dispatch holds `ir_raw_handler_lock` while calling handlers, so slow/buggy decoders can block the raw thread.
- Study notes: map the three storage entry points (`store`, `store_with_timeout`, `store_with_filter`) to hardware styles: duration-reporting, edge-reporting, and low-buffer devices.

## `sources/bpf-next/drivers/media/rc/rc-loopback.c`
- Purpose: virtual `rc-core` loopback driver for testing raw transmit/receive behavior without real hardware.
- Important symbols: `struct loopback_dev`, RX mask flags `RXMASK_NARROWBAND`/`RXMASK_WIDEBAND`, and callbacks for TX mask/carrier/duty/range, idle, wideband mode, carrier reporting, and wakeup filtering.
- Core behavior: `loop_tx_ir()` validates carrier range and RX mask, replays the TX pulse/space buffer back into `ir_raw_event_store_with_filter()`, optionally emits a `carrier_report`, then appends a fake silence of `dev->timeout` and calls `ir_raw_event_handle()`.
- Integration role: module init allocates `RC_DRIVER_IR_RAW`, enables all IR decoders and all wakeup encoders, and exposes rich rc-core control points for exercising protocol switching, wake filters, and looped-back raw streams.
- Dependencies: `rc-core` raw store/encode helpers and standard module lifecycle APIs.
- Risks: global singleton `loopdev` means one shared virtual device; timing is synthetic rather than wall-clock accurate; long pulses deliberately trigger `ir_raw_event_overflow()`.
- Study notes: `loop_set_wakeup_filter()` is useful because it exercises `ir_raw_encode_scancode()` end-to-end and loops the encoded wake sequence straight back into the raw path.

## `sources/bpf-next/drivers/media/rc/rc-main.c`
- Purpose: main `rc-core` device/keymap/protocol/sysfs management layer that bridges hardware drivers to input, LIRC, raw decoders, and wakeup filtering.
- Important symbols: `protocols[]` metadata table, global keymap list `rc_map_list`, `rc_allocate_device()`/`rc_register_device()`/`rc_unregister_device()`, scancode table helpers, key event timers, and sysfs protocol/filter handlers.
- Keymap handling: `rc_map_get()` can autoload map modules; `ir_create_table`, `ir_resize_table`, `ir_establish_scancode`, `ir_update_mapping`, `ir_setkeycode`, and `ir_getkeycode` manage a sorted scancode→keycode map per device.
- Input/event flow: `rc_keydown`, `rc_keydown_notimeout`, `rc_repeat`, and `rc_keyup` drive `input_dev` events, repeat timers, LED feedback, and LIRC scancode notifications.
- Protocol/filter sysfs: `show/store_protocols`, `show/store_wakeup_protocols`, and `show/store_filter` expose runtime protocol enablement and scancode filtering; `ir_raw_load_modules()` requests decoder modules on demand.
- Registration flow: `rc_register_device()` allocates a minor, optionally prepares raw-event support, builds sysfs groups based on driver capabilities, registers LIRC before the input device, and starts the raw-event thread for raw receivers.
- Dependencies: input core, LED trigger API, ida, device/sysfs class support, LIRC hooks, and internal raw-event helpers from `rc-core-priv.h`.
- Risks: protocol/filter state is spread across device lock, raw-handler lock, timers, and input callbacks; wakeup filter validation depends on protocol-specific masks; dynamic module loading affects runtime behavior.
- Study notes: follow `rc_allocate_device()` → `rc_prepare_rx_device()` → `rc_register_device()` first; that sequence defines what a driver must populate and when raw-vs-scancode devices diverge.

## `sources/bpf-next/drivers/media/rc/redrat3.c`
- Purpose: USB transceiver driver for RedRat3 devices supporting raw IR receive, transmit, wideband learning, timeout control, and LED feedback.
- Important symbols: RedRat command constants (`RR3_*`), packed wire structs `redrat3_header`, `redrat3_irdata`, `redrat3_error`, and per-device `struct redrat3_dev`.
- Receive path: async USB bulk URBs accumulate RedRat packets across transfers (`redrat3_read_packet_start/continue/get_ir_data`), decode length tables and sample indices in `redrat3_process_ir_data()`, optionally emit `carrier_report`, append a trailing timeout, then call `ir_raw_event_handle()`.
- Transmit path: `redrat3_transmit_ir()` converts raw durations to RedRat length-table encoding, emits a bulk transfer, then issues `RR3_TX_SEND_SIGNAL`; carrier is set via `redrat3_set_tx_carrier()`.
- Device control: `redrat3_reset()` programs firmware parameters from module params (`length_fuzz`, `minimum_pause`, `periods_measure_carrier`); timeout is read/written through `RR3_GET_IR_PARAM`/`RR3_SET_IR_PARAM`; LED blink and learning mode use control URBs.
- Integration role: `redrat3_init_rc_dev()` registers an `RC_DRIVER_IR_RAW` device with timeout control, TX, carrier-report toggling, and the Hauppauge keymap; USB probe wires endpoints, URBs, LED class device, and detector startup.
- Risks: packet reassembly uses a single shared buffer for narrow and wide URBs, so correctness depends on device/transfer behavior; several control paths log unexpected firmware return values but keep going; TX blocks overlapping sends with `transmitting` only in software.
- Study notes: understand the RedRat wire format first: a header, a length table, and `sigdata` indices. The driver’s receive and transmit code mirror that format closely.

## `sources/bpf-next/drivers/media/rc/serial_ir.c`
- Purpose: platform/serial-port IR receiver/transmitter driver that samples modem-status changes or drives UART pins for several discrete hardware designs.
- Important symbols: `struct serial_ir_hw` hardware descriptor table, hardware types (`IR_HOMEBREW`, `IR_IRDEO`, `IR_ANIMAX`, `IR_IGOR`), global module params (`type`, `io`, `irq`, `iommap`, `ioshift`, `softcarrier`, `sense`, `txsense`), and singleton `struct serial_ir`.
- Receive path: UART modem-status IRQs are handled in `serial_ir_irq_handler()`, edge intervals are measured with `ktime_get()`, converted to microseconds, fed through `frbwrite()` noise filtering/merging, and pushed into `ir_raw_event_store_with_filter()`. A timer injects timeout events.
- Transmit path: `serial_ir_tx()` walks pulse/space arrays using hardware-specific `send_pulse`/`send_space`; homebrew/Igor can generate a software carrier, while IRdeo writes encoded bytes to UART TX.
- Integration role: probe allocates `RC_DRIVER_IR_RAW`, conditionally exposes TX/carrier/duty callbacks depending on hardware variant, requests I/O region and IRQ, initializes UART registers, auto-detects signal polarity if requested, and registers with `rc-core`.
- Dependencies: UART register programming, platform device wrapper, raw-event APIs, and optional `CONFIG_IR_SERIAL_TRANSMITTER`.
- Risks: uses global singleton state and module parameters, so only one active device/configuration is supported; timing and IRQ behavior are hardware-dependent; `sinp`/`soutp` still use port I/O even when `iommap` is non-zero, despite comments describing memory-mapped access.
- Study notes: read `hardware[]` first to see how each hardware flavor changes pins and TX capabilities, then follow `serial_ir_irq_handler()` for the receive model.

## `sources/bpf-next/drivers/media/rc/st_rc.c`
- Purpose: raw IR/UHF receiver driver for STMicroelectronics platforms using an SoC IR block with configurable clocking, reset, and wake IRQ support.
- Important symbols: `struct st_rc_device`, register offsets `IRB_*`, interrupt bits, `MAX_SYMB_TIME`, `IRB_SAMPLE_FREQ`, and helper `st_rc_send_lirc_timeout()`.
- Receive path: `st_rc_rx_interrupt()` drains hardware FIFO/status until empty or 10 ms budget expires, converts each hardware tuple of `mark` (`IRB_RX_ON`) and total symbol (`IRB_RX_SYS`) into standard pulse+space events, compensates for clock overrun via `sample_mult/sample_div`, handles overflow, and emits a timeout for the last symbol.
- Hardware init: `st_rc_hardware_init()` deasserts reset, enables the clock, programs sampling divisor and max symbol period, tracks overclocking adjustment factors, and inverts RX polarity.
- Integration role: `st_rc_probe()` requires DT `rx-mode` (`"uhf"` or `"infrared"`), allocates `RC_DRIVER_IR_RAW`, sets `rx_resolution=100`, timeout to `MAX_SYMB_TIME`, wires open/close handlers, requests IRQ, and enables wake support.
- Dependencies: clocks, reset controller, DT property parsing, wake IRQ helpers, and `rc-core` raw receive path.
- Risks: overclock compensation is integer-scaled and approximate; IRQ handler emits raw events directly without `*_with_filter`; probe does not use devm allocation for `rc_dev`, so cleanup relies on explicit unregister/free paths.
- Study notes: the big comment explaining ST symbol timing is important; this hardware reports mark duration and total symbol duration, not pulse/space directly.

## `sources/bpf-next/drivers/media/rc/streamzap.c`
- Purpose: USB interrupt-endpoint raw IR receiver for Streamzap remotes with nibble/byte-level decoding into pulse/space timings.
- Important symbols: Streamzap encoding constants (`SZ_PULSE_MASK`, `SZ_SPACE_MASK`, `SZ_TIMEOUT`, `SZ_RESOLUTION`), decoder states (`PulseSpace`, `FullPulse`, `FullSpace`, `IgnorePulse`), and `struct streamzap_ir`.
- Decode model: `sz_process_ir_data()` walks bytes from the URB buffer and interprets half-byte or full-byte pulse/space durations depending on decoder state; `SZ_TIMEOUT` becomes a space of `rdev->timeout`.
- Integration role: `streamzap_init_rc_dev()` allocates an `RC_DRIVER_IR_RAW` device with `RC_MAP_STREAMZAP`; probe validates a single interrupt IN endpoint, allocates coherent USB buffer/URB, sets timeout to `SZ_TIMEOUT * SZ_RESOLUTION`, and starts URB resubmission in `streamzap_callback()`.
- Dependencies: USB interrupt URBs, coherent buffers, and `rc-core` raw filter/store/handle APIs.
- Risks: timeout is hard-coded rather than configurable; stateful decoder depends on byte stream continuity across URBs; all incoming data is immediately re-submitted even after non-fatal decode issues.
- Study notes: focus on the four-state decoder, since that is the device-specific value here; the rest is standard USB rc-core plumbing.

## `sources/bpf-next/drivers/media/rc/sunxi-cir.c`
- Purpose: raw IR receiver driver for Allwinner sunXi SoCs, with SoC-specific FIFO sizes and optional reset handling.
- Important symbols: register/bit definitions for control, RX FIFO, interrupt state, and CIR sample config; `struct sunxi_ir_quirks` and `struct sunxi_ir`.
- Receive path: `sunxi_ir_irq()` clears interrupt status, drains FIFO bytes into `ir_raw_event_store_with_filter()` using each byte’s top bit as pulse/space and low 7 bits as sample count, handles overflow via `ir_raw_event_overflow()`, and marks idle on packet-end interrupts.
- Timeout handling: `sunxi_ir_set_timeout()` converts user-visible microseconds to/from hardware idle-threshold units with `sunxi_usec_to_ithr()` and `sunxi_ithr_to_usec()`, then programs `SUNXI_IR_CIR_REG`.
- Hardware init: clock/reset enable, CIR mode selection, timeout/noise programming, input inversion, FIFO interrupt thresholds, and global/RX enable.
- Integration role: probe reads DT-compatible quirks, clocks, optional `clock-frequency`, optional `linux,rc-map-name`, allocates `RC_DRIVER_IR_RAW`, sets resolution and timeout bounds from the base clock, registers the rc device, requests IRQ, then initializes hardware.
- Dependencies: DT matching, clock/reset frameworks, platform I/O mapping, PM suspend/resume, and `rc-core`.
- Risks: timeout range is limited by 8-bit hardware threshold math; packet-end and FIFO-available IRQs share one handler path; removal calls `rc_free_device()` before `sunxi_ir_hw_exit()`, so later hardware shutdown still dereferences driver data rather than the rc device.
- Study notes: understand the sample-clock math; `rx_resolution` and timeout bounds are derived from the configured IR clock rather than fixed constants.

## `sources/bpf-next/drivers/media/rc/ttusbir.c`
- Purpose: USB isochronous raw IR receiver for TechnoTrend hardware with a bulk-controlled activity LED.
- Important symbols: `NUM_URBS`, per-sample timing constants `US_PER_BYTE`/`US_PER_BIT`, `struct ttusbir`, LED handlers, and IR decode path `ttusbir_process_ir_data()`.
- Receive path: each 128-byte isoch buffer is treated as 128 samples, one bit per sample-byte; `0xfe` means silence, `0x00` means pulse, mixed values indicate one edge within the byte and are split into two events. Events are fed through `ir_raw_event_store_with_filter()` and handled only if something changed.
- LED path: brightness changes update a 5-byte bulk command buffer and submit a bulk URB asynchronously; `ttusbir_set_led()` uses `led_complete` to prevent URB reuse races.
- Integration role: probe finds an alternate setting with one 0x20 bulk-out and one 0x10 isoch-in endpoint, allocates 4 isoch URBs plus one bulk URB, registers an `RC_DRIVER_IR_RAW` device with map `RC_MAP_TT_1500`, then submits all receive URBs.
- Dependencies: USB alternate-setting inspection, isochronous URBs, LED classdev, and raw rc-core.
- Risks: `if (!tt || !rc || buffer)` in probe appears inverted and would treat successful `buffer` allocation as failure; if literal, probe never succeeds. Timing accuracy is bounded by bit corruption assumptions noted in the comment.
- Study notes: the decode comment about bit 0 garbage is central to understanding why `v = buf[i] & 0xfe` and why reported resolution is `2 * US_PER_BIT`, not `US_PER_BIT`.

## `sources/bpf-next/drivers/media/rc/winbond-cir.c`
- Purpose: full-featured Winbond Super-I/O CIR driver supporting raw RX, raw TX, wake-on-CIR matching, and carrier reporting.
- Important symbols: large register map for wake, enhanced-function, and banked SP3 UART blocks; `struct wbcir_data`; RX/TX state enums; supported wake protocols enum; module params `invert` and `txandrx`.
- Receive path: banked UART RX FIFO bytes are decoded in `wbcir_irq_rx()` as run-length-coded 10 us or 2 us units depending on carrier-report mode; idle transitions are managed via `wbcir_idle_rx()`, which can also finalize carrier measurement.
- Carrier reporting: `wbcir_set_carrier_report()` reprograms sampling resolution and oversampling, resets the enhanced counter, and `wbcir_carrier_report()` converts counter/pulse duration into a measured carrier event.
- Transmit path: `wbcir_tx()` converts user durations to 10 us units, stores them in `txbuf`, and `wbcir_irq_tx()` fills the hardware FIFO in interrupt context using run-length encoded bytes and end-of-transmission signaling.
- Wakeup handling: `wbcir_shutdown()` translates supported wake scancode filters for RC5, NEC-family, and RC6-family into match/mask byte arrays in wake registers, or disables wake matching if the current configuration is unsupported.
- Integration role: probe allocates an `RC_DRIVER_IR_RAW` device with RX/TX/carrier-report/wakeup callbacks, registers LED feedback, claims three I/O regions plus IRQ, initializes hardware banks, and enables wake capability.
- Risks: complex banked register programming and shared IRQ-state machine make suspend/resume and TX/RX concurrency subtle; only one TX output mask bit may be active; wake encoding is protocol-specific and only supports a limited set of protocols.
- Study notes: split study into three planes: SP3 banked runtime IR path, enhanced-function carrier/TX helpers, and CEIR wake-matcher programming in `wbcir_shutdown()`.

## `sources/bpf-next/drivers/media/rc/xbox_remote.c`
- Purpose: USB scancode receiver for the Xbox DVD Movie Playback Kit IR dongle.
- Important symbols: vendor IDs, 6-byte packet format comment in `xbox_remote_input_report()`, `struct xbox_remote`, and open/close callbacks that submit/kill one interrupt URB.
- Receive path: interrupt URB callback validates a fixed 6-byte payload and reports `data[2..3]` as a little-endian `RC_PROTO_XBOX_DVD` scancode via `rc_keydown()`.
- Integration role: probe validates a single interrupt IN endpoint, allocates `RC_DRIVER_SCANCODE`, builds product/path strings, assigns default keymap `RC_MAP_XBOX_DVD`, initializes the URB, and registers the rc device. The device only starts receiving when the rc device is opened.
- Dependencies: USB interrupt URBs and `rc-core` scancode mode.
- Risks: the driver ignores the reported `last_press_ms` fields beyond comments; malformed packets are logged and dropped; there is no explicit repeat or keyup logic beyond what rc-core timeout handling provides.
- Study notes: this is a minimal scancode-mode driver, useful as a contrast with the raw-mode USB receivers in the same directory.

## `sources/bpf-next/drivers/media/spi/Kconfig`
- Purpose: Kconfig menu for media SPI adapters in this subtree.
- Important symbols/configuration: guarded by `if VIDEO_DEV && SPI`; defines `CXD2880_SPI_DRV` and `VIDEO_GS1662`; includes an ancillary-driver comment shown only when `MEDIA_HIDE_ANCILLARY_SUBDRV && SPI`.
- Dependency model: `CXD2880_SPI_DRV` depends on `DVB_CORE && SPI` and defaults to `m` when `MEDIA_SUBDRV_AUTOSELECT` is off; `VIDEO_GS1662` depends on `SPI && VIDEO_DEV` and selects `MEDIA_CONTROLLER` plus `VIDEO_V4L2_SUBDEV_API`.
- Integration role: controls whether `cxd2880-spi.o` and `gs1662.o` are compiled from the sibling `Makefile`.
- Risks: none in logic beyond standard Kconfig dependency interactions; `CXD2880_SPI_DRV`’s default module behavior is conditional and easy to miss when debugging build coverage.
- Study notes: this file is small but defines the build-time reachability of `cxd2880-spi.c`.

## `sources/bpf-next/drivers/media/spi/Makefile`
- Purpose: build rules for the media SPI subdirectory.
- Important symbols/configuration: adds `ccflags-y += -I $(srctree)/drivers/media/dvb-frontends/cxd2880`, then maps `CONFIG_CXD2880_SPI_DRV` to `cxd2880-spi.o` and `CONFIG_VIDEO_GS1662` to `gs1662.o`.
- Integration role: the extra include path is specifically required for the CXD2880 frontend headers used by `cxd2880-spi.c`.
- Risks: the custom include path couples this directory to a frontend subtree outside the local directory; missing or moved headers would break the SPI adapter build.
- Study notes: the comment enforces alphabetical ordering by Kconfig symbol, which helps keep generated diffs stable.

## `sources/bpf-next/drivers/media/spi/cxd2880-spi.c`
- Purpose: SPI transport adapter that turns a Sony CXD2880 tuner/demod into a DVB adapter with demux support and hardware PID filtering.
- Important symbols: filter limits `CXD2880_MAX_FILTER_SIZE`, SPI transfer limits `BURST_WRITE_MAX` and `MAX_TRANS_PKT`, transport-buffer status struct `cxd2880_ts_buf_info`, PID filter config structs, and main state `struct cxd2880_dvb_spi`.
- SPI protocol: `cxd2880_write_reg()` writes register sub-addressed bursts; `cxd2880_spi_read_ts_buffer_info()` reads status via command `0x20`; `cxd2880_spi_read_ts()` pulls `packet_num * 188` bytes after a `0x10` command; `cxd2880_spi_clear_ts_buffer()` sends `0x03`.
- Demux/feed integration: `cxd2880_start_feed()` and `cxd2880_stop_feed()` maintain a 32-entry PID filter plus a special all-PID case for `pid == 0x2000`; changes are pushed to hardware through `cxd2880_update_pid_filter()`. When the first feed starts, a kernel thread begins polling TS buffer status and feeding packets into `dvb_dmx_swfilter()`.
- Probe path: optional `vcc` regulator enable, `dvb_register_adapter()`, frontend attach via `cxd2880_attach`, frontend registration, `dvb_dmx_init()`, `dvb_dmxdev_init()`, and demux frontend connect.
- Dependencies: SPI core, regulators, DVB adapter/frontend/demux infrastructure, and external CXD2880 frontend code via `"cxd2880.h"`.
- Risks: TS polling thread uses a fixed 500 ms batching policy and sleeps 10 ms when idle, so latency is intentionally buffered; PID table management is manual and slot-based; stop-feed error paths can overwrite `ret` with `kthread_stop()` failures. Probe also has a visible bug: `if (!tt || !rc || buffer)`-style issue does not exist here, but several paths assume hardware commands succeed before continuing.
- Study notes: the most important architecture point is that this file is transport/demux glue, not tuner/demod logic. Focus on the SPI command format, PID filter programming, and the TS polling thread.
