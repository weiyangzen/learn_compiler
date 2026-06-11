## `sources/bpf-next/drivers/comedi/drivers/ni_tio.c`
Purpose: core shared implementation for NI general-purpose counters (GPCT) used by other Comedi drivers, covering register access, mode/clock/gate routing, insn config/read/write, initialization, and device object lifetime. Important symbols: variant-specific source/gate constants, `ni_tio_write/read`, soft-register cache helpers (`ni_tio_set_bits`, `ni_tio_get_soft_copy`), clock/gate translation (`ni_*_clk_src`, `ni_*_set_gate*`, `ni_tio_get_*`), routing APIs, and `ni_gpct_device_construct/destroy`; dependencies are Comedi core types plus driver-supplied `read`/`write` callbacks and route-name macros from included headers.

Integration role: this is the reusable hardware-abstraction layer beneath NI board drivers, translating generic `INSN_CONFIG_*` and routing requests into STC/TIO register writes while maintaining a per-chip software mirror protected by `regs_lock`. Risks/study notes: behavior diverges heavily by `ni_gpct_variant`; some m-series gate2/source-subselect paths are explicitly undocumented/FIXME, several operations trust cached register state, counter writes on channel 0 are noted unsafe while armed, and routing APIs only expose gate/A/B/Z selectors, not full source-clock routing.

## `sources/bpf-next/drivers/comedi/drivers/ni_tio.h`
Purpose: public interface for the NI GPCT support layer. Important symbols/config: `enum ni_gpct_register` defines the logical register namespace used by all backends, `enum ni_gpct_variant` selects e-series/m-series/660x behavior, `struct ni_gpct` stores per-counter runtime state, and `struct ni_gpct_device` owns callback hooks, cached registers, counter array, locking, and routing tables.

Integration role: consumers include board drivers and `ni_tiocmd.c`; the header exposes construction/destruction, insn handlers, command support entry points, interrupt/DMA helpers, and routing APIs. Risks/study notes: `regs` is a software shadow indexed as `[num_chips][NITIO_NUM_REGS]`, so correct chip/counter indexing is central; ABI stability depends on the register enum ordering matching backend register maps.

## `sources/bpf-next/drivers/comedi/drivers/ni_tio_internal.h`
Purpose: private register/mask/macro layer shared by `ni_tio.c` and `ni_tiocmd.c`. Important symbols/config: `NITIO_*_REG()` selectors, `GI_*` bit encoders/decoders for command/mode/input/gate/count/DMA/interrupt/status fields, `ni_tio_counting_mode_registers_present()`, and internal function declarations for bit-safe register updates, arming, and gate programming.

Integration role: this file is the bitfield contract between generic GPCT logic and board-specific callback implementations. Risks/study notes: correctness depends on these macro encodings exactly matching NI silicon; there are overlapping semantic bits across variants (`GI_M_*` vs `GI_660X_*`), so call sites must always branch by variant before using them.

## `sources/bpf-next/drivers/comedi/drivers/ni_tiocmd.c`
Purpose: asynchronous command/DMA support split from `ni_tio.c` to avoid a hard dependency there on MITE DMA. Important symbols: `ni_tio_configure_dma`, `ni_tio_input_cmd`, `ni_tio_cmd_setup`, `ni_tio_cmd/cmdtest/cancel`, interrupt acknowledgment helpers, and `ni_tio_handle_interrupt`; dependencies are `mite.h`, `ni_routes.h`, the internal GPCT API, and Comedi async command semantics.

Integration role: this is the command-mode companion for NI counter subdevices, preparing MITE DMA, validating trigger/routing arguments, arming counters, and translating hardware interrupt/error conditions into Comedi async events. Risks/study notes: output commands are explicitly unsupported, interrupt-driven non-DMA commands are unsupported, some start-trigger validation is deferred/commented out, and e-series gate IRQ ack behavior differs from m-series/660x because DMA can auto-ack certain conditions.

## `sources/bpf-next/drivers/comedi/drivers/ni_usb6501.c`
Purpose: USB Comedi driver for the NI USB-6501 digital I/O device plus its simple onboard counter, with the protocol reverse-engineered and documented in comments. Important symbols/config: fixed request/response packet templates, `ni6501_port_command`, `ni6501_counter_command`, endpoint discovery/buffer allocation, DIO/counter insn handlers, and `ni6501_auto_attach`; dependencies are `comedi_usb`, bulk USB transport, endpoint descriptors, and a mutex-serialized request path.

Integration role: exposes one DIO subdevice (24 channels) and one counter subdevice (single 32-bit counter) by encoding high-level Comedi operations into vendor USB bulk packets. Risks/study notes: response validation is strict `memcmp` against templates, so protocol quirks would fail hard; packet fields are manually patched by offsets, big-endian counter payloads are handled by casting into buffers, and there is no streaming/interrupt path beyond synchronous bulk exchanges.

## `sources/bpf-next/drivers/comedi/drivers/pcl711.c`
Purpose: ISA driver for Advantech/ADLink PCL-711 family multifunction boards with AI, AO, DI, DO, and optional paced/IRQ-driven AI commands. Important symbols/config: board table with per-model channel/range/IRQ limits, register/bit definitions, AI mode helpers (`pcl711_ai_set_mode`, `pcl711_ai_cmdtest/cmd/cancel`), mux/gain setup, AO/DI/DO insn handlers, and 8254 pacer allocation.

Integration role: creates four subdevices and uses Comedi command infrastructure when IRQ is present, otherwise only immediate insns. Risks/study notes: AI command mode only supports single-channel chanlists (`len_chanlist = 1`), IRQ routing differs by board (`pcl711b` encodes IRQ in mode register while others use jumpers), and attach unconditionally clears two AO channels even on one-channel boards.

## `sources/bpf-next/drivers/comedi/drivers/pcl724.c`
Purpose: simple Comedi wrapper around one or more 8255 DIO blocks for several ISA/PC104 digital boards. Important symbols/config: `pcl724_board` metadata, optional 96-vs-144 DIO selection for some boards, custom `pcl724_8255mapped_io` for PET-48 boards with unusual addressing, and `pcl724_attach` which instantiates 8255-backed subdevices.

Integration role: almost all board behavior is delegated to `comedi_8255`; this file mainly handles resource sizing, layout quirks, and subdevice count. Risks/study notes: no interrupt support, PET-48 port remapping depends on `iobase >> 12` encoding, and board option `[2]` changes both I/O range and visible subdevice count for dual-mode boards.

## `sources/bpf-next/drivers/comedi/drivers/pcl726.c`
Purpose: driver for several AO-centric boards with optional 16-bit DIO and minimal external-trigger interrupt support. Important symbols/config: per-board AO range lists, `pcl726_private.rangelist[]` for per-channel output ranges, AO write path with bipolar `comedi_offset_munge`, DIO handlers, and the lightweight interrupt subdevice command path using `cmd_running`.

Integration role: exposes AO plus optional DI/DO, and for IRQ-capable ACL-6126 adds a 1-channel command-read DIO interrupt subdevice representing external trigger events. Risks/study notes: interrupt support does not report source data beyond a dummy sample, per-channel AO ranges are driven entirely by config options, and board-specific DIO register layouts diverge (`pcl727` vs others).

## `sources/bpf-next/drivers/comedi/drivers/pcl730.c`
Purpose: low-level digital I/O driver for a broad set of isolated/TTL boards with varying register layouts but no interrupt support. Important symbols/config: large board table capturing layout flags (`is_pcl725`, `is_acl7225b`, `is_ir104`, `has_ttl_io`, `has_readback`), generic `pcl730_do_insn_bits`, `pcl730_get_bits`, and per-subdevice `private` offsets indicating which register bank to access.

Integration role: builds the correct mix of isolated output/input and optional TTL input/output subdevices from board metadata. Risks/study notes: correctness depends on `private` offset selection matching the board layout comments; some boards expose readback for outputs and some do not, so initial state restoration is board-specific.

## `sources/bpf-next/drivers/comedi/drivers/pcl812.c`
Purpose: multifunction ISA driver for a wide family of Advantech/ADLink/ICP DAS boards, supporting synchronous AI plus paced/IRQ/DMA command acquisition, AO, DI, and DO. Important symbols/config: large board table by `board_type`, many model-specific AI range tables, `pcl812_private` state for DMA, differential mode, ext trigger, range correction, and command handlers covering DMA setup, channel/range programming, interrupt processing, polling, cancel, and reset.

Integration role: this is a feature-rich Comedi AI driver that adapts one codebase to many slightly different boards through config options and board flags, using 8254 pacing and optional ISA DMA. Risks/study notes: DMA only really works for one-channel scans, EOS wakeups can disable DMA usefulness, several range tables depend on user jumper/config correctness, `pcl812_handle_eoc()` appears to compute `next_chan` from `cur_chan` without advancing it, and board-option parsing is dense enough to warrant careful trace-by-board.

## `sources/bpf-next/drivers/comedi/drivers/pcl816.c`
Purpose: AI-focused driver for PCL-816/PCL-814B with DMA-backed command acquisition plus basic DI/DO immediate support. Important symbols/config: register map with scan-range programming, `pcl816_private` DMA/cancel state, channel-list validation (`check_channel_list`), DMA setup, AI command/poll/cancel/interrupt handlers, and simple DIO accessors.

Integration role: exposes one AI subdevice with async support only when both IRQ and DMA are successfully allocated, plus DI/DO and an unused piggyback slot placeholder. Risks/study notes: attach marks the AI subdevice `SDF_CMD_READ | SDF_DIFF` before checking IRQ, but actual async hooks are conditional; command mode requires continuous/repeating chanlists that the onboard mux can represent, and cancel defers some cleanup through an `ai_cmd_canceled` flag observed in IRQ context.

## `sources/bpf-next/drivers/comedi/drivers/pcl818.c`
Purpose: multifunction driver for PCL-818/PCL-718 variants with optional FIFO, DMA, paced/ext-trigger AI commands, AO, DI, and DO. Important symbols/config: board table with FIFO/DMA/range differences, `pcl818_private` command/DMA/FIFO state plus active chanlist tracking, FIFO register accessors, `check_channel_list`, AI command/cancel/interrupt paths, and range-table selection that depends on model and config options.

Integration role: implements the more complex async AI data path among these ISA boards, selecting IRQ-only, FIFO, or DMA transfer modes while validating that hardware channel sequencing matches the programmed chanlist. Risks/study notes: FIFO support is explicitly untested and only available at certain base addresses/JP6 settings, cancel may defer DMA cleanup until an interrupt arrives, `range_pcl818hg_ai` declares 10 entries but lists 12 initializers in the prompt, and channel-dropout detection is treated as a Comedi async error.

## `sources/bpf-next/drivers/comedi/drivers/pcm3724.c`
Purpose: driver for PCM-3724 digital I/O using two 8255 devices plus extra direction/enable control registers for the line buffers. Important symbols/config: board-specific direction and gate-control register bits, `compute_buffer`, `do_3724_config`, `enable_chan`, and an overridden `insn_config` that couples Comedi DIO configuration to both 8255 mode words and external buffer controls.

Integration role: reuses generic 8255 subdevices but adds board-specific semantics for per-port direction and tristate enable. Risks/study notes: enabling is tracked in a private bitmask per 8255 block, configuration masks split port C into high/low nibbles, and correct behavior depends on the external 74HCT245 gating model described in comments rather than standard 8255 semantics alone.

## `sources/bpf-next/drivers/comedi/drivers/pcmad.c`
Purpose: minimal AI-only driver for Winsystems PCM-A/D12 and PCM-A/D16. Important symbols/config: tiny board table with `ai_maxdata`, status/LSB/MSB registers, `pcmad_ai_eoc`, and `pcmad_ai_insn_read`; configuration controls single-ended vs differential mode and unipolar vs bipolar encoding.

Integration role: exposes a single AI subdevice using polling conversions and simple postprocessing for 12-bit right-shifted data and bipolar two’s-complement munging. Risks/study notes: comments describe options `[2]` and `[3]`, but `attach` uses `it->options[1]` to choose differential mode and `it->options[2]` for range polarity, so study config indexing carefully before assuming documentation and code match.

## `sources/bpf-next/drivers/comedi/drivers/pcmda12.c`
Purpose: straightforward AO-only driver for the PCM-D/A-12, including an optional “simultaneous transfer” mode. Important symbols/config: fixed AO range table, `pcmda12_private.simultaneous_xfer_mode`, AO write/read handlers, and `pcmda12_ao_reset`; dependencies are only core Comedi immediate-mode helpers and raw port I/O.

Integration role: exposes one 8-channel AO subdevice with readback and implements the board’s latching behavior by performing a dummy read to trigger output updates. Risks/study notes: the configured range is jumper-defined and Comedi range selection is informational, simultaneous mode delays hardware update until a later read, and attach enforces an even 16-port boundary by requiring a 32-byte alignment window.

## `sources/bpf-next/drivers/comedi/drivers/pcmmio.c`
Purpose: multifunction PC/104 driver for PCM-MIO with 16-bit AI, 8-channel AO, and two 24-bit DIO banks, one of which supports edge-triggered interrupt commands. Important symbols/config: separate AI/AO serial-style command/status register sets, paged WS16C48 DIO register access (`pcmmio_dio_read/write`), interrupt control (`pcmmio_start_intr`, `pcmmio_handle_dio_intr`, `pcmmio_cmd/cmdtest/cancel`), and synchronous AI/AO insn handlers that account for ADC/DAC command pipelining.

Integration role: combines multiple resource blocks on one board and maps DIO edge interrupts into Comedi async events/samples, while AI/AO remain immediate-mode. Risks/study notes: paged DIO access relies on careful spinlock protection; the prompt shows `PCMMIO_PAGE_MASK` using `PCMUIO_PAGE(3)`, which looks like a typo; DIO interrupt polarity is encoded via nonzero `CR_RANGE` or `CR_AREF`; and AO subdevice flags are `SDF_READABLE` despite implementing writes, which is worth checking against intended semantics.
