## `sources/bpf-next/sound/pci/korg1212/korg1212.c`
- Purpose: full ALSA PCI driver for the Korg 1212 I/O card. It owns PCI bring-up, DSP firmware download (`korg/k1212.dsp`), mailbox/doorbell command transport, DMA buffer setup, IRQ handling, PCM playback/capture, mixer controls, and a proc status page.
- Key symbols/config: `struct snd_korg1212` is the driver state hub; `enum CardState` and `snd_korg1212_Send1212Command()` define the card state machine and command protocol; `KorgAudioFrame` / `KorgSharedBuffer` describe the DMA/shared-memory ABI with the DSP; `snd_korg1212_playback_ops` / `snd_korg1212_capture_ops` expose ALSA PCM; `snd_korg1212_controls` exposes routing, monitor volume/phase, sync source, and ADC attenuation controls.
- Dependencies/integration: depends on Linux PCI/MMIO/firmware APIs plus ALSA core/control/PCM layers. Probe path is `snd_korg1212_probe()` -> `snd_korg1212_create()` -> firmware DMA staging -> reboot/download/boot DSP -> `snd_pcm_new()` + mixer/proc registration. IRQs drive both DSP lifecycle events and `snd_pcm_period_elapsed()`.
- Risks/study notes: several visible logic hazards stand out. `snd_korg1212_OnDSPDownloadComplete()` sets `READY` and then immediately overwrites it with `DSP_COMPLETE`, which makes the post-init state machine hard to trust. `snd_korg1212_control_volume_put()` checks `>= k1212MaxVolume` instead of `<=`, so ordinary volume updates appear rejected. `snd_korg1212_control_route_put()` compares against `volumeData[]` instead of `routeData[]`, so route change detection is likely wrong. `snd_korg1212_control_info()` publishes ADC attenuation min/max reversed. The driver also holds spinlocks across long MMIO/`udelay()` sequences in multiple places, so latency/lock contention is part of the hardware contract here.

## `sources/bpf-next/sound/pci/lola/Makefile`
- Purpose: builds the Digigram Lola ALSA PCIe driver as a multi-object module.
- Key symbols/config: `snd-lola-y := lola.o lola_pcm.o lola_clock.o lola_mixer.o`; `lola_proc.o` is included only with `CONFIG_SND_DEBUG`; `obj-$(CONFIG_SND_LOLA) += snd-lola.o`.
- Dependencies/integration: this is standard kbuild glue tying controller, PCM, clock, mixer, and optional proc-debug code into one module.
- Risks/study notes: debug proc support is compile-time optional, so behavior and observability differ between debug and non-debug kernels.

## `sources/bpf-next/sound/pci/lola/lola.c`
- Purpose: top-level Lola controller/PCI driver. It manages BAR setup, CORB/RIRB command transport, interrupt servicing, codec tree discovery, and card creation before delegating PCM/clock/mixer details to sibling files.
- Key symbols/config: `corb_send_verb()`, `lola_update_rirb()`, and `rirb_get_response()` implement the pseudo-HDA verb path; `lola_interrupt()` handles stream and controller IRQs; `reset_controller()`, `setup_corb_rirb()`, and `lola_parse_tree()` perform hardware initialization; `lola_create()` and `__lola_probe()` assemble the ALSA card.
- Dependencies/integration: depends on `lola.h` register/verb definitions plus helpers from `lola_pcm.c`, `lola_clock.c`, `lola_mixer.c`, and optional `lola_proc.c`. Probe order is PCI enable -> BAR mapping -> controller reset -> IRQ request -> stream-count discovery from `DEVER` -> CORB/RIRB setup -> parse widgets -> create PCM/mixer/proc -> register card.
- Risks/study notes: the file is robust about transport failure, including fallback from IRQ-driven RIRB completion to polling mode. The main maintenance hazard is that controller init and codec tree parsing are tightly coupled to hardware-reported widget order and counts; any firmware/FPGA variation must still satisfy the expected vendor/function-type/capability sequence or probe aborts.

## `sources/bpf-next/sound/pci/lola/lola.h`
- Purpose: shared hardware ABI header for the Lola driver family.
- Key symbols/config: BAR0/BAR1 register offsets, DSD stream register layout, CORB/RIRB control bits, widget verbs/parameters, capability extraction macros, `struct lola`, `struct lola_stream`, `struct lola_pcm`, `struct lola_clock_widget`, and `struct lola_mixer_widget`. Helper macros like `lola_readl()` / `lola_dsd_write()` encode the MMIO access model.
- Dependencies/integration: every Lola translation unit includes this header; it is the contract between the controller, PCM, clock, mixer, and proc-debug code.
- Risks/study notes: this file is effectively the driver’s internal ABI. Fixed-size arrays (`MAX_STREAM_COUNT`, `MAX_SAMPLE_CLOCK_COUNT`, `LOLA_MIXER_DIM`) must stay consistent with hardware-reported limits validated at runtime. Small mistakes in these bit/mask macros would corrupt device programming across the whole module.

## `sources/bpf-next/sound/pci/lola/lola_clock.c`
- Purpose: clock widget and granularity management for Lola devices.
- Key symbols/config: `lola_sample_rate_convert()` decodes Digigram’s packed rate encoding; `lola_set_granularity()` programs `LOLA_VERB_SET_GRANULARITY_STEPS`; `lola_init_clock_widget()` parses the clock list; `lola_enable_clock_events()`, `lola_set_clock_index()`, `lola_set_clock()`, and `lola_set_sample_rate()` manage active clock selection.
- Dependencies/integration: called from `lola_parse_tree()` during widget discovery and from PCM setup when stream rates are chosen. Unsolicited clock events are fed from `lola_queue_unsol_event()` in `lola.c`.
- Risks/study notes: external clocks are only accepted when already current and valid; switching logic mainly supports internal clocks plus tracking unsolicited updates for external ones. `check_gran_clock_compatibility()` is central: granularity constrains maximum usable rate, so rate and buffer geometry are not independent.

## `sources/bpf-next/sound/pci/lola/lola_mixer.c`
- Purpose: pin discovery, mixer widget setup, analog gain control, digital source-gain control, and optional input SRC control for Lola boards.
- Key symbols/config: `lola_init_pin()`/`lola_init_pins()` classify pins and read amp capabilities; `lola_init_mixer_widget()` computes mixer matrix topology and masks; `lola_mixer_set_src_gain()` and `lola_mixer_set_mapping_gain()` update BAR1 mixer memory and notify firmware; `lola_create_mixer()` registers ALSA controls and seeds default routing/gain in `init_mixer_values()`.
- Dependencies/integration: relies on codec verbs from `lola.c`, hardware layout macros from `lola.h`, and BAR1 memory-mapped mixer arrays. The mixer state is part of `lola_reset_setups()` in `lola.c`.
- Risks/study notes: the destination-gain matrix controls are explicitly disabled under `#if 0` with a “FIXME: buggy mixer matrix handling” note, which is an important signal that only a subset of the hardware mixer is considered safe. Default initialization hardcodes 0 dB as raw value `336` and installs diagonal routing assumptions that are board-layout aware.

## `sources/bpf-next/sound/pci/lola/lola_pcm.c`
- Purpose: ALSA PCM implementation for Lola streams, including BDL programming, stream grouping, sample-rate locking, synchronized trigger timing, and period updates.
- Key symbols/config: `struct lola_stream` state is driven by `lola_pcm_open()`, `lola_pcm_prepare()`, and `lola_pcm_trigger()`; `setup_bdle()` / `lola_setup_periods()` build the BDL; `lola_set_stream_config()` sends HDA verbs for format/stream-id binding; `lola_setup_controller()` programs DSD registers; `lola_pcm_update()` feeds ALSA period elapsed callbacks from IRQ context.
- Dependencies/integration: uses controller/codec helpers from `lola.c`, rate selection from `lola_clock.c`, and stream-count metadata discovered during probe. `snd_pcm_group_for_each_entry()` is used to synchronize linked streams across the same card.
- Risks/study notes: BDL capacity is tight. ALSA allows up to 8 periods, but SG fragmentation can split one period into multiple BDLEs, and `setup_bdle()` hard-fails once `LOLA_MAX_BDL_ENTRIES` is exceeded. Pointer reporting is based on the DSD `LPIB`, so it is hardware-backed, unlike some older drivers in this subset. Sample rate is effectively locked while any stream is open via `ref_count_rate`.

## `sources/bpf-next/sound/pci/lola/lola_proc.c`
- Purpose: debug-only proc instrumentation for inspecting codec topology, issuing raw codec verbs, and dumping BAR/DSD registers.
- Key symbols/config: `lola_proc_codec_read()` walks the parsed widget tree; `lola_proc_codec_rw_write()` / `_read()` provide raw verb I/O; `lola_proc_regs_read()` dumps BAR0/BAR1 and all DSD registers; `lola_proc_debug_new()` registers `codec`, `codec_rw`, and `regs`.
- Dependencies/integration: only built when `CONFIG_SND_DEBUG` enables `lola_proc.o`; hook is called from `__lola_probe()` after PCM/mixer creation.
- Risks/study notes: `codec_rw` is powerful and bypasses normal safety checks, but it is debug-only. The helpers do little error checking when printing, so proc output is best read as low-level inspection rather than a validated status report.

## `sources/bpf-next/sound/pci/lx6464es/Makefile`
- Purpose: builds the Digigram LX6464ES driver from its front-end and low-level core objects.
- Key symbols/config: `snd-lx6464es-y := lx6464es.o lx_core.o`; `obj-$(CONFIG_SND_LX6464ES) += snd-lx6464es.o`.
- Dependencies/integration: standard kbuild aggregation; the entire driver is split into ALSA-facing logic and DSP/interrupt core logic.
- Risks/study notes: there is no optional debug object here; all debugging hooks live inside the two compiled units.

## `sources/bpf-next/sound/pci/lx6464es/lx6464es.c`
- Purpose: ALSA-facing LX6464ES driver. It performs PCI setup, Xilinx/DSP/EtherSound initialization, PCM lifecycle management, one playback mute control, and a proc level meter.
- Key symbols/config: `lx_caps` advertises 2..64 channels and 16/24-bit formats; `lx_init_dsp()` sequences board reset/test/EtherSound/MAC/version/granularity; `lx_pcm_open()/prepare()/trigger()/hw_free()` wrap the lower-level pipe/stream/buffer operations; `lx_control_playback_switch` is the sole visible mixer control.
- Dependencies/integration: depends heavily on `lx_core.c` for command transport, IRQs, pipe/stream management, buffer submission, metering, and mute control. Probe path is `snd_lx6464es_probe()` -> `snd_lx6464es_create()` -> DSP init -> PCM/proc/control creation -> card registration.
- Risks/study notes: the most serious visible issue is buffer sizing: `lx_trigger_start()` computes `bytes_per_frame = channels * 3` for all formats even though the driver advertises 16-bit PCM too, so 16-bit DMA programming looks wrong. Error propagation is also fragile: many low-level helpers return positive board/DSP error codes, but this file often checks only `err < 0`, so hardware-reported failures can be mistaken for success. Resource cleanup on prepare failures is incomplete as well: if `lx_hardware_open()` or `lx_hardware_start()` fails after pipe allocation/opening, the error path does not clearly release the pipe before returning.

## `sources/bpf-next/sound/pci/lx6464es/lx6464es.h`
- Purpose: shared driver state/header for LX6464ES.
- Key symbols/config: `struct lx6464es` stores card/PCI pointers, locks, PLX/DSP mappings, message state (`struct lx_rmh`), board sample-rate/granularity, DMA buffers, and one playback/capture `struct lx_stream`; `enum lx_stream_status` drives trigger scheduling.
- Dependencies/integration: included by both `lx6464es.c` and `lx_core.c`; it bridges ALSA-facing code with the DSP transport layer defined in `lx_core.h`.
- Risks/study notes: the header exposes only one playback stream and one capture stream at the ALSA level, even though the board can carry many channels; multi-channel operation is implemented within a single logical stream rather than many ALSA substreams.

## `sources/bpf-next/sound/pci/lx6464es/lx_core.c`
- Purpose: low-level LX6464ES transport/core layer. It wraps DSP and PLX register access, builds mailbox commands (`rmh`), polls for replies, manages pipes/streams/buffers, exposes peak/mute helpers, and implements hardirq/threaded-irq handling.
- Key symbols/config: `dsp_port_offsets[]` / `plx_port_offsets[]` define MMIO maps; `dsp_commands[]` is the MicroBlaze command table; `lx_message_send_atomic()` is the critical command path; pipe helpers (`lx_pipe_*`), stream helpers (`lx_stream_*`), and buffer helpers (`lx_buffer_*`) encode the firmware protocol; `lx_interrupt()` and `lx_threaded_irq()` split fast ack from async event processing.
- Dependencies/integration: used by `lx6464es.c` for every hardware operation. The threaded IRQ path replenishes DMA buffers and calls `snd_pcm_period_elapsed()` when async end-of-buffer events arrive.
- Risks/study notes: `lx_message_send_atomic()` returns raw firmware error codes for many failures instead of always converting to negative `errno`. That is manageable inside this file, but upper layers sometimes test only `< 0`, creating a cross-file bug surface. The command path also busy-waits in microsecond polling loops up to ~40 ms, which is a deliberate real-time tradeoff. Async event handling is period-driven and software-managed rather than based on a hardware byte pointer.

## `sources/bpf-next/sound/pci/lx6464es/lx_core.h`
- Purpose: public internal API for the LX6464ES low-level core.
- Key symbols/config: register enums (`eReg_*`, `ePLX_*`), `struct lx_rmh`, prototypes for DSP/pipe/stream/buffer/level/IRQ helpers, stream-format helper constants, and `unpack_pointer()` for 64-bit DMA addresses.
- Dependencies/integration: included by `lx6464es.h` and `lx_core.c`; it is the contract between the ALSA-facing layer and the low-level messaging/IRQ layer.
- Risks/study notes: this header mixes hardware register definitions, protocol helpers, and semantic stream-state constants. It also duplicates `START_STATE` / `PAUSE_STATE`, which is harmless but a maintenance smell.

## `sources/bpf-next/sound/pci/lx6464es/lx_defs.h`
- Purpose: protocol/constants header for the LX6464ES DSP/EtherSound command set.
- Key symbols/config: frequency-counter decoding thresholds, `CONFES` bitfields, async IRQ masks, buffer/granularity limits, command opcodes (`CMD_00`..`CMD_13`), pipe/stream/buffer flag enums, format bitfields, and a large set of board/driver error codes (`ED_*`, `EB_*`).
- Dependencies/integration: consumed by `lx_core.h`/`lx_core.c` to construct and interpret mailbox traffic and interrupt status.
- Risks/study notes: the error-code namespace is not Linux `errno`; it is a packed firmware/board status space. That matters because callers must translate or explicitly test nonzero return values, and some visible code in this subset does not do that consistently.
