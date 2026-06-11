## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.c`
- Core hardware-decoder implementation for the ImgTec IR block: preprocesses per-protocol decoder tables, converts abstract timings into register values, manages rc-core protocol/filter changes, and drives suspend/repeat/wakeup behavior.
- Key symbols are the global `img_ir_decoders[]` registry, timing conversion helpers (`img_ir_timing_range_convert()`, `img_ir_timings_convert()`), decoder lifecycle (`img_ir_set_decoder()`, `img_ir_change_protocol()`), ISR path (`img_ir_isr_hw()`), and PM/clock hooks (`img_ir_enable_wake()`, `img_ir_change_frequency()`).
- Depends on `img-ir.h` register accessors/macros, `img-ir-hw.h` decoder structs, rc-core (`rc_keydown()`, `rc_repeat()`, filters/protocol callbacks), timers, spinlocks, and optional common clock + PM support.
- Main risks/study points are concurrency and mode transitions: timers are explicitly torn down around decoder switches, filter state changes also rewrite IRQ enables, and hardware quirks can temporarily disable the decoder and restore it via `suspend_timer`.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.h`
- Public hardware-decoder interface/header for the ImgTec driver family: defines code types, timing/filter/control structs, decoder callback ABI, runtime hardware state, and `CONFIG_IR_IMG_HW` stubs.
- Important types are `struct img_ir_decoder`, `struct img_ir_control`, timing structs, `struct img_ir_filter`, `struct img_ir_reg_timings`, and `struct img_ir_priv_hw`; these form the contract used by per-protocol files and the main driver.
- Depends on `rc-core.h` for protocol/filter enums and exposes extern decoder instances (`img_ir_nec`, `img_ir_jvc`, etc.), so it is the central compile-time integration point for protocol modules.
- Study note: the decoder ABI is intentionally split between static protocol description (`timings`, `control`, `repeat`) and interrupt-safe translation callbacks (`scancode`, `filter`).

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-jvc.c`
- Declares the JVC hardware-decoder profile plus JVC-specific scancode/filter translation for the ImgTec block.
- `img_ir_jvc_scancode()` requires exactly 16 bits and emits `RC_PROTO_JVC`; `img_ir_jvc_filter()` remaps rc-core scancode bytes into hardware raw-bit ordering.
- Integration is through the exported `img_ir_jvc` `struct img_ir_decoder`, using pulse-distance timing with `unit = 527500` ns and fixed 16-bit free-time constraints.
- Study note: this file is pure protocol description/translation; all register programming and interrupt handling live in `img-ir-hw.c`.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-nec.c`
- Provides the ImgTec hardware profile for NEC-family protocols, including NEC, NECX, and NEC32 decode/filter conversion.
- `img_ir_nec_scancode()` distinguishes variants by inverse-byte checks and uses `bitrev8()` for NEC32’s transmitted bit order; `img_ir_nec_filter()` either honors an exact protocol bit or infers one from the scancode/mask shape.
- Exported `img_ir_nec` enables repeat handling (`repeat = 108`) with alternate repeat timings, so `img-ir-hw.c` can switch into repeat mode after first keydown.
- Risk/study point: filter generation is variant-sensitive; wake filters pass a single protocol bit, while normal filters may guess based on which scancode fields are populated.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.c`
- Raw-mode companion for the ImgTec block: forwards edge interrupts to rc-core software decoders instead of using the hardware protocol engine.
- `img_ir_refresh_raw()` de-duplicates back-to-back rise/fall IRQ noise using `last_status`, reports edges with `ir_raw_event_store_edge()`, and `img_ir_echo_timer()` emits a final sample after `ECHO_TIMEOUT_MS`.
- Depends on `img-ir.h` register access, rc-core raw APIs, timers, and the shared driver spinlock.
- Study note: the echo timer is essential because software decoders expect a terminating sample even when the hardware stops producing edges.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.h`
- Header for ImgTec raw-mode support, defining `struct img_ir_priv_raw`, function prototypes, and `CONFIG_IR_IMG_RAW` no-op stubs.
- The runtime state is intentionally small: `rdev`, edge-echo `timer`, and `last_status`.
- Integration role is feature gating: callers can compile against one API regardless of whether raw mode is enabled in Kconfig.
- Study note: `img_ir_raw_enabled()` mirrors the hardware-side `img_ir_hw_enabled()` pattern from `img-ir-hw.h`.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc5.c`
- Supplies the RC-5 decoder profile for the ImgTec hardware engine.
- `img_ir_rc5_scancode()` compensates for a documented decoder quirk by shifting `raw >>= 2`, extracts start/toggle/address/command fields, and emits `RC_PROTO_RC5`; filtering is explicitly unsupported (`-EINVAL`).
- The exported `img_ir_rc5` uses the secondary decoder path (`decodend2`, `bitoriend2`) with biphase timing and fixed 14-bit frame length.
- Risk/study point: lack of hardware filter support means rc-core filter requests will fail for RC-5 on this hardware path.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-rc6.c`
- RC-6 hardware-decoder profile for the ImgTec block, limited here to RC6 mode 0 scancodes.
- `img_ir_rc6_scancode()` documents and compensates for header/trailer corruption from the hardware decoder, validates mismatched trailer halves, rejects nonzero modes, and returns `RC_PROTO_RC6_0`; filtering is unsupported.
- `img_ir_rc6` uses biphase mode, active-high input polarity, custom extracted timings instead of nominal protocol timings, and fixed 21-bit free-time bounds.
- Study note: this file is mostly a hardware-workaround layer; the comments explain the on-wire/header mismatch better than any external spec would.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sanyo.c`
- Defines Sanyo support for the ImgTec hardware decoder, reusing NEC-like timings but with 42-bit payload validation.
- `img_ir_sanyo_scancode()` accepts repeat frames with zero length, validates inverted 13-bit address and 8-bit data fields, and emits `RC_PROTO_SANYO`; `img_ir_sanyo_filter()` constructs the 42-bit raw match mask.
- The exported decoder enables repeat mode with NEC-like repeat timings and fixed 42-bit free-time limits.
- Study note: this is a good example of protocol reuse at the timing level but divergence at the frame-layout level.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sharp.c`
- Sharp protocol profile for the ImgTec hardware decoder, using the secondary decoder-without-leader path.
- `img_ir_sharp_scancode()` only accepts the first 15-bit half-frame (`exp=1`, `chk=0`) and drops the echoed second half; `img_ir_sharp_filter()` can only meaningfully constrain the first part when command bits are masked.
- `img_ir_sharp` sets `decoden = 0`, `decodend2 = 1`, and `d1validsel = 1`, with fixed microsecond timings rather than unit-scaled ones.
- Risk/study point: filter semantics are asymmetric because Sharp transmits a two-part message but the hardware-facing filter only matches the first accepted half cleanly.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-sony.c`
- Sony SIRC hardware-decoder profile, supporting Sony12/Sony15/Sony20 variants on the ImgTec engine.
- `img_ir_sony_scancode()` chooses protocol by bit length and currently enabled protocol mask; `img_ir_sony_filter()` either honors an exact protocol request or guesses from populated device/subdevice bits, with special handling for overlapping hardware mask fields.
- The exported decoder uses pulse-length mode with `unit = 600000` ns and a free-time range spanning 12 to 20 bits.
- Risk/study point: the filter path exposes a hardware limitation directly: some high device bits and subdevice bits alias, so masks are logically merged for Sony12.

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir.h`
- Shared private header for the ImgTec IR driver family: register offsets, bitfield macros, `struct img_ir_priv`, and MMIO access helpers.
- Important configuration surfaces are the control/status/IRQ/timing register definitions and the composition of `struct img_ir_priv` from raw and hardware subdrivers.
- Depends on Linux IO APIs and includes both `img-ir-raw.h` and `img-ir-hw.h`, making it the internal glue layer between the transport driver and the two decoding modes.
- Study note: nearly every behavioral detail in `img-ir-hw.c` maps directly to one of these register field macros.

## `sources/bpf-next/drivers/media/rc/imon.c`
- Large USB driver for newer SoundGraph iMON devices, covering IR receive, panel/knob keys, optional mouse/touch input, and VFD/LCD display I/O via character devices and sysfs.
- Central state lives in `struct imon_context`; key integration functions are protocol switching (`imon_ir_change_protocol()`), packet parser (`imon_incoming_packet()`), device setup (`imon_init_intf0()`, `imon_init_intf1()`, `imon_init_rdev()`), display writes (`vfd_write()`, `lcd_write()`), and USB probe/disconnect paths.
- Depends heavily on USB core, rc-core, input subsystem, sysfs, timers, mutex/spinlock/RCU/refcount primitives, and static device tables keyed by vendor/product IDs and front-panel key tables.
- Main risk/study areas are lifetime and concurrency: two USB interfaces can share one context, disconnect must coordinate open file descriptors, and both RX URBs reuse the same `usb_rx_buf`, which is worth scrutinizing because interface 0 and 1 callbacks can run concurrently.

## `sources/bpf-next/drivers/media/rc/imon_raw.c`
- USB raw-IR driver for older “IR only” iMON hardware that delivers sampled pulse/space bitmaps rather than onboard-decoded scancodes.
- `imon_ir_data()` interprets the first 5 bytes as 40 time slices of 250 µs, flips pulse/space runs using `fls64()`, and marks idle when packet 10 arrives; `imon_ir_rx()` resubmits the interrupt URB.
- Integration is straightforward: allocate one raw rc-core device, one interrupt URB, and map the device to `RC_MAP_IMON_RSC`.
- Study note: unlike `imon.c`, this driver is intentionally narrow and delegates all protocol understanding to rc-core raw decoders.

## `sources/bpf-next/drivers/media/rc/ir-hix5hd2.c`
- Platform raw-IR receiver driver for HiSilicon hix5hd2/hi3796cv300 SoCs, handling clock/power setup, raw-symbol extraction, and rc-core registration.
- Important pieces are `struct hix5hd2_soc_data`, `hix5hd2_ir_clk_enable()`, `hix5hd2_ir_config()`, the IRQ handler `hix5hd2_ir_rx_interrupt()`, and OF matching via `hix5hd2_ir_table`.
- Depends on platform resources, optional syscon/regmap for clock/reset bits, rc-core raw mode, OF properties (`linux,rc-map-name`), and PM hooks.
- Risk/study point: `hix5hd2_ir_config()` contains several shift/mask expressions without protective parentheses; as written, precedence can zero or misplace fields, so this function deserves close review before trusting the programmed register layout.

## `sources/bpf-next/drivers/media/rc/ir-imon-decoder.c`
- rc-core raw protocol decoder/encoder for the iMON IR protocol, including the remote’s stick-as-mouse vs stick-as-keyboard behavior.
- The state machine is in `ir_imon_decode()`, with `IMON_CHKBITS` modeling the protocol’s unusual per-bit check fields; `ir_imon_decode_scancode()` also synthesizes relative mouse events and keyboard-direction remaps.
- Depends on rc-core private raw-decoder infrastructure and input reporting through `dev->input_dev`.
- Study note: this decoder is not just scancode extraction; it carries device-behavior policy (`stick_keyboard`) that mirrors what the hardware-facing iMON driver also has to manage.

## `sources/bpf-next/drivers/media/rc/ir-jvc-decoder.c`
- Raw decoder/encoder for JVC pulse-distance protocol in rc-core.
- `ir_jvc_decode()` uses a compact state machine with explicit repeat detection: first full frame emits `rc_keydown()`, later identical no-header frames emit `rc_repeat()`. `ir_jvc_encode()` delegates modulation to `ir_raw_gen_pd()`.
- Important constants are the JVC timing macros and `ir_jvc_timings`; dependencies are `bitrev8()` and rc-core raw helper APIs.
- Study note: the code stores both `bits` and `old_bits`, making the repeat path easy to compare against the hardware-decoder implementation in `img-ir-jvc.c`.

## `sources/bpf-next/drivers/media/rc/ir-mce_kbd-decoder.c`
- rc-core raw decoder/encoder for Microsoft’s MCIR-2 keyboard/mouse IR protocol, producing direct input events rather than only remote-control scancodes.
- Key elements are the large `kbd_keycodes[]` translation table, the dual-mode decoder in `ir_mce_kbd_decode()`, keyboard timeout cleanup via `mce_kbd_rx_timeout()`, and mouse/keyboard event helpers.
- Depends on rc-core raw internals, timers, spinlocks, input event APIs, and also emits `lirc_scancode_event()` for userspace visibility.
- Risk/study point: keyboard key release is timeout-driven for nonzero scancodes, so missed timers or unusual frame loss can leave keys logically pressed until the timeout path clears them.

## `sources/bpf-next/drivers/media/rc/ir-nec-decoder.c`
- rc-core raw decoder/encoder for NEC, NECX, and NEC32 protocols with repeat handling.
- `ir_nec_decode()` tracks `is_nec_x` and `necx_repeat`, reconstructs bytes with `bitrev8()`, and delegates variant identification to `ir_nec_bytes_to_scancode()`; `ir_nec_encode()` converts canonical scancodes back to raw NEC bit layout.
- Important dependencies are rc-core raw helpers (`ir_raw_gen_pd()`), shared NEC scancode conversion logic, and protocol-specific timing constants.
- Study note: this file is the software analogue of `img-ir-nec.c`; comparing the two clarifies which variant decisions are protocol semantics versus hardware-translation quirks.

## `sources/bpf-next/drivers/media/rc/ir-rc5-decoder.c`
- Raw decoder/encoder for RC5, RC5X-20, and StreamZap-style RC5-SZ in rc-core.
- `ir_rc5_decode()` is a Manchester state machine with an RC5X gap detector (`STATE_CHECK_RC5X`); the encoder selects among `ir_rc5_timings`, `ir_rc5x_timings`, and `ir_rc5_sz_timings`.
- Depends on enabled protocol masks in `dev->enabled_protocols`, rc-core Manchester helpers, and protocol-specific bit extraction logic.
- Study note: protocol selection is length- and gap-sensitive; the same prefix can flow into RC5, RC5X, or RC5-SZ depending on observed structure and enabled masks.

## `sources/bpf-next/drivers/media/rc/ir-rc6-decoder.c`
- Raw decoder/encoder for RC6-0 and RC6-6A variants, including RC6_MCE.
- `ir_rc6_decode()` parses a common prefix, a doubled trailer/toggle bit, then length-based body payloads; for 32-bit 6A frames it recognizes MCE/Zotac/Kathrein customer codes and strips the MCE toggle bit from the reported scancode.
- Depends on rc-core Manchester helpers and uses multiple timing templates to model prefix, doubled toggle, and payload sections.
- Study note: variant detection is layered: mode comes from the header, then final protocol identity comes from payload length and, for 32-bit 6A, the customer-code prefix.

## `sources/bpf-next/drivers/media/rc/ir-rcmm-decoder.c`
- Raw decoder/encoder for Philips RCMM 32/24/12-bit protocols using 2-bit symbols encoded by space length.
- `ir_rcmm_decode()` builds 2 bits per symbol, can early-complete 12/24-bit frames through `rcmm_miscmode()`, and treats the 32-bit mode bitfield as optionally carrying a toggle.
- Depends on rc-core pulse/space helpers, enabled protocol masks, and the small `rcmmspace[]` table used by the encoder.
- Study note: unlike most decoders here, “decode failure” from an impossible symbol can mean “shorter valid frame”, which is why `rcmm_miscmode()` sits on the error path.

## `sources/bpf-next/drivers/media/rc/ir-sanyo-decoder.c`
- rc-core raw decoder/encoder for the 42-bit Sanyo protocol, reusing NEC-like timing.
- `ir_sanyo_decode()` recognizes a very long repeat space, validates command/inverse-command bytes, reconstructs the 13-bit address with bit reversal, and emits `RC_PROTO_SANYO`; `ir_sanyo_encode()` builds the raw 42-bit frame layout.
- Depends on `bitrev8/16`, rc-core pulse-distance helpers, and fixed timing constants that intentionally mirror NEC.
- Study note: address inverse validation is not rechecked in the raw decoder; it trusts the address packing enough to only verify command bytes explicitly.

## `sources/bpf-next/drivers/media/rc/ir-sharp-decoder.c`
- rc-core raw decoder/encoder for Sharp protocol, including the echoed second half of the transmission.
- `ir_sharp_decode()` measures full symbol period from stored pulse length plus current space, waits for both 15-bit halves, checks the second half as an inverted echo, then emits `RC_PROTO_SHARP`; the encoder emits two 15-bit halves in sequence.
- Depends on `bitrev8()`, rc-core pulse-distance generation, and explicit echo/trailer timing constants.
- Study note: this software decoder sees the full two-half message, whereas `img-ir-sharp.c` intentionally only accepts the first half due to hardware mode limitations.

## `sources/bpf-next/drivers/media/rc/ir-sony-decoder.c`
- rc-core raw decoder/encoder for Sony SIRC 12/15/20-bit protocols.
- `ir_sony_decode()` distinguishes variants by final bit count, reverses payload bit order into canonical `device/subdevice/function`, and gates emission on `enabled_protocols`; encoding uses `ir_raw_gen_pl()`.
- Important dependencies are rc-core pulse-length helpers and the shared Sony timing constants.
- Study note: trailer handling is permissive: after each bit space it can either continue another bit or fall into `STATE_FINISHED` once the remaining space is long enough.

## `sources/bpf-next/drivers/media/rc/ir-spi.c`
- Transmit-only IR LED driver that uses an SPI device as the waveform generator for rc-core raw TX.
- `ir_spi_tx()` converts pulse/space durations from microseconds into carrier-cycle counts, expands them into a `u16` sample stream, enables a regulator around `spi_sync_transfer()`, and returns `count` on success; carrier and duty cycle are configured by `ir_spi_set_tx_carrier()` and `ir_spi_set_duty_cycle()`.
- Depends on SPI, regulator, firmware properties (`led-active-low`, `duty-cycle`), and rc-core raw TX registration.
- Risk/study point: memory usage scales with total carrier cycles, not with the number of pulse/space segments, so long transmissions can allocate very large temporary buffers.

## `sources/bpf-next/drivers/media/rc/ir-xmp-decoder.c`
- Raw decoder for XMP protocol; there is decode support only, no encoder.
- `ir_xmp_decode()` collects 16 nibble-duration fields separated by leader pulses, derives a divider from the known “15” nibble, checks both half-frame checksums, reconstructs address/subaddress/OBC bytes, and treats nonzero toggle as repeat.
- Depends on rc-core raw handler registration and `bitrev.h`, though reconstruction here is nibble-based rather than simple bit reversal.
- Study note: this decoder is duration-normalization heavy; it tolerates sender drift by deriving symbol scale from the message itself instead of hard-coding exact nibble widths.

## `sources/bpf-next/drivers/media/rc/ir_toy.c`
- USB driver for Infrared Toy / IR Droid devices, supporting both raw receive and transmit through rc-core.
- Core logic centers on the device state machine (`STATE_IRDATA`, `STATE_COMMAND`, `STATE_TX`), command helpers (`irtoy_command()`, `irtoy_setup()`), RX parsing in `irtoy_response()`, and TX chunking in `irtoy_tx()` with device-fed pacing.
- Depends on USB bulk endpoints, completions, rc-core raw RX/TX interfaces, and device-specific ASCII/binary commands for versioning, sample mode, carrier programming, and transmit start.
- Risk/study point: RX parsing and command/TX completion share one global state variable, so unexpected incoming IR during command/TX phases is a correctness concern the code tries to mitigate by resetting and re-entering sample mode before transmission.
