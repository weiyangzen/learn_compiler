## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.h`
- Purpose: central A/V decoder header for the CX23418 integrated analog decoder/digitizer; defines input routing enums, per-subdevice state, register map, and public helpers used by audio/VBI/core code.
- Important symbols: `enum cx18_av_video_input` encodes composite/S-Video/component routing via bit-packed values; `enum cx18_av_audio_input` covers serial and analog inputs; `struct cx18_av_state` stores V4L2 subdev/control state plus VBI slicer timing offsets.
- Configuration/ABI surface: large `CXADEC_*` register map plus audio standard constants like `CXADEC_SELECT_AUDIO_STANDARD_*` and preference/detection codes; these numeric definitions are effectively the driver’s hardware contract.
- Dependencies/integration: depends on V4L2 subdev/control APIs and forward-declared `struct cx18`; inline helpers `to_cx18_av_state`/`to_sd` connect generic V4L2 objects back to driver state; function prototypes split responsibilities across `cx18_av-core.c`, `-firmware.c`, `-audio.c`, and `-vbi.c`.
- Risks/study notes: packed input enum values are not plain ordinal IDs, so callers must treat them as register-routing bitfields; VBI line comments explain a nontrivial conversion from slicer-reported line counts to actual field lines, which is easy to misuse elsewhere.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-firmware.c`
- Purpose: loads and verifies the A/V decoder firmware file `v4l-cx23418-dig.fw`, then programs post-load audio/I2S and autodetection state.
- Important flow: `cx18_av_loadfw()` requests firmware, repeatedly resets the Mako core, writes each firmware byte through `CXADEC_DL_CTL`, retries per-byte and per-load, finalizes with start commands, and toggles audio mux state in host register `CX18_AUDIO_ENABLE`.
- Verification logic: `cx18_av_verifyfw()` forces the 8051 into upload mode, walks `CXADEC_DL_CTL`’s auto-increment readback path, and compares expected `(mode | byte<<16 | addr)` values against hardware readback.
- Dependencies/integration: uses A/V MMIO helpers from `cx18-av-core.h`, host register IO from `cx18-io.h`, and Linux firmware loading; called after main device initialization to bring the decoder DSP side up.
- Risks/study notes: firmware loading is explicitly unreliable enough to need retries; magic addresses like `0x8100` and `0x09CC` are documented only in comments, so maintenance depends on those comments; mux toggling around `CX18_AUDIO_ENABLE` suggests hardware state can stick unless forced through transitions.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-vbi.c`
- Purpose: implements A/V decoder-side VBI setup and decoding for raw and sliced VBI modes.
- Important symbols: `sliced_vbi_did[]` identifies expected ancillary data DID bytes; `struct vbi_anc_data` models the decoder’s ancillary packet layout; `decode_vps()` translates VPS biphase symbols using a lookup table.
- Key functions: `cx18_av_g_sliced_fmt()` reads line-control registers into V4L2 service maps; `cx18_av_s_raw_fmt()` and `cx18_av_s_sliced_fmt()` program output mode and line-selection registers; `cx18_av_decode_vbi_line()` validates ancillary headers, maps SDIDs to V4L2 service types, fixes up field line numbers via `slicer_line_offset`, and does parity/VPS decode checks.
- Dependencies/integration: depends on `cx18_av_std_setup()`, decoder register accessors, V4L2 VBI structs, and `parity8()` from kernel bitops; higher-level ioctl/fileops code uses these helpers to configure capture and parse data.
- Risks/study notes: raw register literals (`0x404`, `0x424`, `0x47f`, etc.) mirror names from the header but are used directly here; PAL/NTSC line ranges are hardcoded and must stay aligned with standard setup; bad ancillary framing silently yields `type=0/line=0`.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-cards.c`
- Purpose: board database for CX18 cards plus small helpers that expose card-defined video/audio inputs to V4L2.
- Important content: static `struct cx18_card` entries encode per-board capabilities, mux hardware, physical input routing (`CX18_AV_*`), tuner choices, DDR timings, GPIO reset/audio-mux behavior, and optional PCI-ID match tables.
- Key helpers: `cx18_get_card()` indexes the built-in card list; `cx18_get_input()` and `cx18_get_audio_input()` map card tables into `struct v4l2_input`/`struct v4l2_audio` responses.
- Dependencies/integration: uses definitions from `cx18-cards.h`, driver-wide card type IDs, A/V input enums from `cx18-av-core.h`, and external tuner/mux constants like `CS5345_IN_*`.
- Risks/study notes: many entries carry “FIXME” or “experimenters needed” comments, so some tables are best-effort hardware descriptions; DDR and GPIO values are board-critical magic numbers; `video_type - 1` / `audio_type - 1` indexing assumes table constants stay contiguous.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-cards.h`
- Purpose: shared board-description schema and capability/input flag definitions.
- Important symbols: `CX18_HW_*` bit flags classify subordinate hardware; `CX18_CARD_INPUT_*` constants define logical input types; `CX18_CAP_ENCODER` bundles the V4L2 capability set exported by analog encoder cards.
- Data model: `struct cx18_card` aggregates per-board routing, GPIO policy, tuner probing addresses, DDR parameters, and optional PCI match tables; smaller structs describe video/audio inputs, GPIO reset/audio routing, tuner compatibility, and DDR setup.
- Dependencies/integration: used by probe, GPIO, I2C, audio/video routing, and card-query paths; effectively the static board ABI inside the driver.
- Risks/study notes: `name` and `comment` are non-const `char *` even though all current users pass string literals; array sizes (`MAX_VIDEO_INPUTS`, `MAX_AUDIO_INPUTS`, `MAX_TUNERS`) constrain all board definitions.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-controls.c`
- Purpose: implements `cx2341x_handler_ops` callbacks that translate generic encoder-control changes into CX18-specific side effects.
- Important functions: `cx18_s_stream_vbi_fmt()` enables/disables IVTV-style sliced-VBI insertion into MPEG PS streams and lazily allocates per-frame insertion buffers; `cx18_s_video_encoding()` updates the A/V decoder subdev format for MPEG-1 half-width encoding; `cx18_s_audio_sampling_freq()` propagates codec sample-rate changes to audio hardware; `cx18_s_audio_mode()` stores dualwatch stereo mode.
- Dependencies/integration: bridges the cx2341x control handler, V4L2 subdev interface, and driver VBI state; `cx18_cxhdl_ops` is installed during core device init.
- Risks/study notes: buffer allocation failure partially mutates VBI insertion state and must unwind carefully; VBI insertion is restricted to specific stream/container types by policy here, not by a capability query.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-controls.h`
- Purpose: tiny declaration header exporting `cx18_cxhdl_ops`.
- Integration role: included where the cx2341x control handler is initialized.
- Study note: no local state or macros; this file exists purely to separate the callback table definition from consumers.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-driver.c`
- Purpose: main PCI driver, module parameter handling, probe/remove lifecycle, first-open firmware sequencing, and high-level card autodetection.
- Important configuration: extensive module params control card/tuner/radio forcing, TV standard override, debug mask, PCI latency policy, and per-stream DMA buffer sizing/counts; `MODULE_PARM_DESC` text documents the user-facing tuning surface.
- Key flows: `cx18_process_options()` validates/derives stream buffer geometry and card choice; `cx18_probe()` performs V4L2 registration, PCI enable/ioremap, power/memory/GPIO/A/V setup, I2C bring-up, EEPROM-based card refinement, IRQ registration, tuner setup, stream registration, and optional submodule request; `cx18_init_on_first_open()` performs double firmware initialization and initial tuner/input/standard programming.
- Dependencies/integration: central glue across PCI, V4L2, firmware, GPIO, I2C, A/V subdev, streams, mailbox API, and tuner helpers; consumes card tables and populates the master `struct cx18`.
- Risks/study notes: initialization order is hardware-sensitive and explicitly redoes memory/SCB setup after EEPROM-driven card changes; first-open firmware path has silicon-workaround duplication and sets failure bits permanently on repeated failure; cleanup path must mirror many partially initialized resources.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-driver.h`
- Purpose: master internal header defining driver-wide constants, debug macros, stream/VBI/mailbox data structures, and the top-level `struct cx18`.
- Important symbols: card IDs, stream type IDs, default buffer sizes/counts, debug flag macros, stream/state flag bits, VBI sample geometry constants, and inline helpers like `cx18_raw_vbi()`/`to_cx18()`.
- Core data structures: `struct cx18_stream` models one encoder/DVB/VB2 stream with buffer/MDL queues; `struct vbi_info` stores current VBI mode plus MPEG-insertion ring; `struct cx18` aggregates PCI/V4L2 device state, AV subdevice state, stream topology, GPIO/I2C/mailbox/IRQ state, and user options.
- Dependencies/integration: pulls in most kernel/media headers plus local mailbox/A/V/chip headers; nearly every source file depends on it.
- Risks/study notes: this file mixes policy, ABI-like constants, and many cross-subsystem structs, so changes have wide ripple effects; comments around sliced VBI are essential context for how “raw” encoder capture is repurposed to carry sliced data.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-dvb.c`
- Purpose: DVB support for cards with digital transport streams, including frontend attachment, stream start/stop hooks, and special demod/tuner firmware handling.
- Important configuration: per-board frontend configs for `s5h1409`, `s5h1411`, `tda18271`, `zl10353`, `mt352`, `xc2028`, `mxl5005s`; firmware file `dvb-cx18-mpc718-mt352.fw` is required for one MT352-based board variant.
- Key flows: `cx18_dvb_register()` sets up the DVB adapter, demux, dmxdev, frontends, and feed lock; `cx18_dvb_start_feed()` ensures core firmware is initialized, configures TS port mode for serial boards, and starts the TS encode stream on first feed; `dvb_register()` attaches board-specific demod/tuner combinations and enables the TS demux clock.
- Dependencies/integration: consumes stream infrastructure, card type IDs, GPIO tuner reset callback, Linux DVB framework APIs, and external demod/tuner drivers.
- Risks/study notes: board support is heavily table-driven and asymmetric across bus 0 vs bus 1; MT352 init depends on opaque firmware-derived register pairs; TS port signaling assumptions differ by card and are only partially documented in code comments.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-dvb.h`
- Purpose: exports DVB register/unregister entry points.
- Integration role: included by stream setup or teardown code that conditionally instantiates DVB support.
- Study note: header is intentionally minimal and inherits all common types through `cx18-driver.h`.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-fileops.c`
- Purpose: V4L2 file operations for encoder/read streams, including stream claiming, read-side buffer handling, capture start/stop, radio open/close mode switching, and mute control.
- Important flows: `cx18_claim_stream()`/`cx18_release_stream()` manage ownership plus implicit MPG-associated VBI/IDX claims; `cx18_get_mdl()` drains completed MDLs and processes internal VBI insertion/dualwatch work; `cx18_read()` copies stream data to userspace, including MPEG PS splice-point detection for injected sliced-VBI packets.
- Integration role: bridges user file descriptors to stream state, mailbox-produced MDLs, VBI processing, and capture commands; also exports claim/release for the ALSA side.
- Dependencies: uses queue helpers, VBI/audio/mailbox/stream helpers, V4L2 events, and timer/VB2 support for YUV paths.
- Risks/study notes: MPG read path contains protocol-aware parsing for MPEG-2 PS pack/video headers and is easy to break; VBI internal-use semantics depend on `s->id == -1` special cases; radio switching is serialized and intentionally rejected during analog capture.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-fileops.h`
- Purpose: declaration header for open/read/close/poll/mmap/capture-control helpers plus exported mute and stream-claim APIs.
- Integration role: consumed by ioctl/stream registration code and the ALSA companion module.
- Study note: this is the public operational surface for the driver’s file layer; implementation details live entirely in `cx18-fileops.c`.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-firmware.c`
- Purpose: initializes chip clocks/DDR, loads CPU and APU firmware images, starts the embedded processors, and provides firmware halt/power helpers.
- Important symbols/config: firmware files `v4l-cx23418-cpu.fw` and `v4l-cx23418-apu.fw`; many clock/PLL/DDR register definitions; `struct cx18_apu_rom_seghdr` describes segmented APU firmware format with `"mgeS"`/`"rdeH"` sync markers.
- Key flows: `load_cpu_fw_direct()` and `load_apu_fw_direct()` copy firmware into paged device memory with readback verification; `cx18_init_power()` programs PLLs and clock trees; `cx18_init_memory()` applies board DDR timings; `cx18_firmware_init()` resets processors, loads firmware, reinitializes the SCB, starts CPU/APU, validates responsiveness with `CX18_CPU_DEBUG_PEEK32`, and finalizes GPIO-related register state.
- Dependencies/integration: tightly coupled to `cx18-io.h`, SCB/mailbox/IRQ setup, and board DDR config from card tables; used during first open and teardown.
- Risks/study notes: almost all register programming uses hardware-specific magic values justified only by comments; firmware loading relies on page-window switching via `cx18_setup_page()` and readback verification, so addressing bugs are catastrophic; timing sleeps are part of the protocol.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-firmware.h`
- Purpose: exports firmware/power/memory initialization and halt routines.
- Integration role: included by probe and first-open paths.
- Study note: no extra state; this header marks the small lifecycle API around the much larger firmware implementation.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.c`
- Purpose: manages GPIO-backed board logic, split into a GPIO audio-mux logical subdevice and a GPIO reset-controller logical subdevice.
- Important functions: `gpio_write()` mirrors cached `gpio_dir`/`gpio_val` into low/high GPIO register banks; `gpio_reset_seq()` asserts/deasserts reset masks with timing delays; `cx18_gpio_init()` seeds GPIO state from the board table and enables XC2028 reset pins when needed.
- Subdevice ops: `gpiomux_*` routes tuner/line/radio audio by board-specific masks; `resetctrl_reset()` exposes reset operations for I2C slaves, Z8F0811 IR, and XC2028 tuners through `V4L2_SUBDEV_CORE_OPS.reset`.
- Dependencies/integration: consumes board GPIO tables, register IO helpers, and XC2028 reset semantics; `cx18_gpio_register()` registers one of the two logical subdevices with the main V4L2 device.
- Risks/study notes: reset logic assumes `active_lo_mask` and `active_hi_mask` are disjoint subsets of configured output bits; comments acknowledge some board GPIO maps are guesses, so runtime behavior may depend on undocumented hardware wiring.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.h`
- Purpose: exports GPIO initialization/registration and defines logical reset request IDs.
- Important symbols: `enum cx18_gpio_reset_type` values (`I2C`, `Z8F0811`, `XC2028`) form the reset control ABI used by the rest of the driver.
- Integration role: used by probe, I2C init, tuner reset callbacks, and ioctl default handling.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.c`
- Purpose: implements the CX23418’s two bit-banged I2C buses, subordinate device registration, and I2C hardware block initialization/reset.
- Important content: static maps `hw_addrs[]`, `hw_bus[]`, and `hw_devicenames[]` connect driver hardware flags to default I2C addresses/buses/device names; low-level `cx18_setscl/setsda/getscl/getsda` callbacks back the `i2c-algo-bit` interface.
- Key flows: `init_cx18_i2c()` builds both `i2c_adapter`s, resets the hardware I2C block if needed, sets clocking/interrupt mode, pulses GPIO-based I2C resets, and registers adapters; `cx18_i2c_register()` probes tuners, fixed-address chips, or IR devices based on hardware bit index; `cx18_find_hw()` returns the first registered subdev with a matching `grp_id`.
- Dependencies/integration: relies on GPIO reset control, register IO/IRQ definitions, V4L2 I2C helpers, and board-specific tuner probe address tables.
- Risks/study notes: the address/bus arrays must stay in exact bit-order sync with `CX18_HW_*`; some hardware is intentionally skipped or special-cased; string building for adapter names appends into a fixed template buffer and assumes sufficient room.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.h`
- Purpose: declares I2C registration, hardware lookup, and bus init/exit functions.
- Integration role: shared across probe and subdevice setup code.
- Study note: `cx18_find_hw()` is the only lookup helper exposed for V4L2 subdevices grouped by hardware bit.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-io.c`
- Purpose: low-level MMIO helper implementation beyond the inline accessors, plus interrupt-mask management and page-window selection.
- Important functions: `cx18_memset_io()` writes aligned byte/word/dword patterns into device memory; `cx18_sw1_irq_enable/disable()` and `cx18_sw2_irq_enable/disable()` maintain cached PCI interrupt masks with status clearing; `cx18_sw2_irq_disable_cpu()` masks firmware-side ack interrupts; `cx18_setup_page()` switches the paged encoder-memory window.
- Dependencies/integration: uses inline MMIO primitives from `cx18-io.h` and IRQ register constants; firmware loading and mailbox code depend on `cx18_setup_page()`.
- Risks/study notes: page setup writes a hardcoded register `0xD000F8`; incorrect page management would corrupt firmware transfers or SCB access.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-io.h`
- Purpose: inline MMIO abstraction layer for raw and normal reads/writes, with readback/retry semantics for write reliability.
- Important API: `cx18_raw_*` access paged memory without byteswapping; `cx18_*` wrappers use normal I/O accessors and retry failed writes up to `CX18_MAX_MMIO_WR_RETRIES`; `cx18_writel_expect()` adds masked expected-value validation; higher-level `cx18_write_reg`/`cx18_read_reg` and `cx18_write_enc`/`cx18_read_enc` target register vs encoder-memory regions.
- Dependencies/integration: every hardware-facing source includes this; reliability policy around MMIO is centralized here.
- Risks/study notes: readbacks are used as correctness checks, not ordering barriers; callers must choose raw vs normal access correctly depending on firmware memory endianness expectations.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.c`
- Purpose: implements V4L2 ioctl operations for format negotiation, input/audio/tuner/standard control, VBI service handling, encoder commands, status reporting, and debug register access.
- Important logic: YUV vs MPEG format negotiation in `*_fmt_vid_cap`; VBI service sanitization/expansion through `select_service_from_set()`, `cx18_expand_service_set()`, and `cx18_get_service_set()`; `cx18_do_s_input()`, `cx18_do_s_frequency()`, and `cx18_do_s_std()` centralize stateful routing/standard changes used by probe and open paths.
- Integration role: `cx18_ioctl_ops` binds user ioctls to stream/VBI/audio/video/tuner/mailbox behavior; `cx18_set_funcs()` installs this ops table on `video_device`s.
- Dependencies: uses V4L2 core, AV subdev VBI ops, stream/fileops helpers, audio/video routing helpers, and the queue-backed IDX stream for `VIDIOC_G_ENC_INDEX`.
- Risks/study notes: `cx18_do_s_input()` compares a board-defined `video_type` against `V4L2_INPUT_TYPE_TUNER`, which only works if those constants align semantically in current tables; VBI service prioritization is policy encoded in this file, not queried from hardware; encoder pause/resume depends on locating a valid active firmware task handle.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-ioctl.h`
- Purpose: exports VBI service helpers, ioctl ops installer, and core setters for standard/frequency/input.
- Integration role: other driver code reuses these helpers instead of open-coding state transitions.
- Study note: `cx18_service2vbi()` is the public bridge from V4L2 service IDs to the driver’s embedded-VBI type IDs.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-irq.c`
- Purpose: top-level IRQ handler for mailbox/software and hardware interrupt sources.
- Important flow: `cx18_irq_handler()` reads SW1/SW2/HW2 status masked by cached enables, acknowledges each source, dispatches SW1 mailbox commands via `epu_cmd()`, and wakes mailbox waiters on SW2 ack interrupts via `xpu_ack()`.
- Dependencies/integration: uses register helpers, mailbox command processing, and IRQ bit definitions; this is the bridge from device interrupts to deferred mailbox work and synchronous API callers.
- Risks/study notes: ordering matters, and the code explicitly handles SW1 first because firmware times out incoming mailboxes quickly; HW2 I2C interrupt handling is noted but unimplemented.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-irq.h`
- Purpose: declares interrupt-related register addresses, HW2/SW1/SW2 bit definitions, and the IRQ handler prototype.
- Integration role: shared by MMIO, firmware, I2C, and IRQ source files.
- Study note: these constants are part of the low-level interrupt ABI across the driver.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.c`
- Purpose: implements bidirectional mailbox protocol with the CX23418 firmware, including synchronous host-to-firmware API calls, IRQ-time intake of firmware-to-host commands, and workqueue-based completion handling.
- Important pieces: `api_info[]` maps command IDs to target processor and timeout behavior; `cx18_api_call()` serializes mailbox use, writes commands/args, triggers SW1 interrupts, waits for ack, and returns firmware error state; `cx18_api_epu_cmd_irq()` snapshots incoming CPU/APU mailboxes in IRQ context and schedules work orders when needed.
- Data-path integration: `epu_dma_done()` turns firmware MDL-ack notifications into stream queue transitions and dispatches data to DVB, ALSA, VB2, or normal read queues; `cx18_api_func()` adapts cx2341x encoder-control commands into mailbox calls.
- Dependencies: requires SCB layout, IRQ primitives, stream/queue helpers, ALSA callback hooks, and extensive driver state from `struct cx18`.
- Risks/study notes: stale mailbox handling is a first-class concern and the code contains explicit mitigation for self-acked or half-updated mailboxes; timeout tuning is command-specific (`API_FAST`, `API_SLOW`); mailbox correctness is central to all capture and firmware interaction.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-mailbox.h`
- Purpose: mailbox protocol declarations shared across firmware, IRQ, and stream-control code.
- Important symbols: `MAX_MB_ARGUMENTS`, processor IDs (`APU`, `CPU`, `EPU`, `HPU`), `struct cx18_mdl_ack`, and `struct cx18_mailbox` mirror firmware-facing mailbox layout.
- Integration role: defines the public API for synchronous calls (`cx18_api`, `cx18_vapi*`) and deferred IRQ command handling (`cx18_api_epu_cmd_irq`, `cx18_in_work_handler`).
- Risks/study notes: mailbox struct layout is hardware/firmware dictated, so field order and sizes are ABI-sensitive.
