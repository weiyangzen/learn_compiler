## `sources/bpf-next/sound/pci/maestro3.c`
- Purpose: monolithic ALSA PCI driver for ESS Maestro3/Allegro/Canyon3D-2, covering PCI probe, DSP/ASSP firmware loading, AC97 codec control, PCM playback/capture, hardware-volume handling, GPIO amp control, and suspend/resume.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`, `external_amp[]`, `amp_gpio[]`; hardware state in `struct snd_m3`; per-stream state in `struct m3_dma`; large register/memory map macros for PCI config, host registers, ASSP code/data memory, kernel data (`KDATA_*`) and client data (`CDATA_*`).
- Dependencies: ALSA core/PCM/AC97/control/info, PCI and DMA APIs, firmware loader (`ess/maestro3_assp_kernel.fw`, `ess/maestro3_assp_minisrc.fw`), optional input layer for hardware volume keys, low-level port I/O.
- Integration role: `snd_m3_create()` wires device enablement, firmware fetch, BAR ownership, DSP init, mixer creation, PCM creation, IRQ registration, and PM state; `module_pci_driver(m3_driver)` exposes the driver to PCI core.
- Runtime model: PCM prepare programs DSP client memory (`snd_m3_pcm_setup1/2`, `snd_m3_playback_setup`, `snd_m3_capture_setup`); trigger toggles DSP readiness/timer usage; interrupt path consumes ASSP timer notifications and advances ALSA periods via `snd_m3_update_ptr()`.
- Hardware-specific behavior: extensive PCI quirk tables for amp GPIO, IrDA GPIO avoidance, hardware-volume debounce, and HP OmniBook GPIO handling; AC97 reset and external amp control are board-sensitive.
- Risks: DSP list packing (`snd_m3_add_list`) never checks `list->max`; `hw_params` silently truncates misaligned DMA addresses instead of rejecting; most ASSP memory handling is hard-coded to Rev B layouts/offsets; capture/playback correctness depends on proprietary firmware contracts encoded only as magic offsets/constants.
- Study notes: follow the lifecycle `probe -> snd_m3_create -> snd_m3_chip_init -> snd_m3_assp_init -> snd_m3_mixer -> snd_m3_pcm`; for debugging audio flow, the critical shared state is `s->inst.data` plus `KDATA_*` timer/list slots.

## `sources/bpf-next/sound/pci/mixart/Makefile`
- Purpose: Kbuild fragment for the Digigram miXart ALSA PCI driver.
- Important symbols/configuration: composite object `snd-mixart-y := mixart.o mixart_core.o mixart_hwdep.o mixart_mixer.o`; module enable gate `obj-$(CONFIG_SND_MIXART) += snd-mixart.o`.
- Dependencies: only Kbuild and the `CONFIG_SND_MIXART` config symbol visible here.
- Integration role: declares the driver as a multi-object module with clear separation between PCM/probe logic, mailbox core, firmware loading, and mixer support.
- Risks: none in isolation; build completeness depends on all four objects matching exported declarations across headers.
- Study notes: this file is the high-level architectural map for the mixart subtree.

## `sources/bpf-next/sound/pci/mixart/mixart.c`
- Purpose: top-level miXart ALSA driver logic: PCI probe/remove, PCM open/close/prepare/trigger/hw_params, pipe/stream lifecycle, procfs helpers, and manager/card allocation.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`; `snd_mixart_ids`; pipe state helpers `mixart_set_pipe_state()` and `mixart_set_clock()`; stream control `mixart_set_stream_state()`; PCM ops tables for analog/digital playback and capture.
- Dependencies: internal headers `mixart.h`, `mixart_core.h`, `mixart_hwdep.h`, `mixart_mixer.h`; ALSA PCM/control/info APIs; PCI/DMA/IRQ APIs; mailbox send helpers from `mixart_core.c`; firmware setup from `mixart_hwdep.c`.
- Integration role: bridges ALSA substreams to embedded-firmware “pipes” and “streams”; owns bufferinfo/flowinfo setup seen by firmware; creates up to `MIXART_MAX_CARDS` ALSA cards under one PCI manager object.
- Resource model: `snd_mixart_add_ref_pipe()` lazily creates streaming groups and binds `flowinfo`/`bufferinfo` entries; open starts the pipe, prepare sets global sample rate/clock, `hw_params` sets stream format and DMA buffer addresses, trigger sends nonblocking stage start/stop messages.
- Proc/debugging: exposes `board_info`, `mixart_BA0`, and `mixart_BA1` proc entries for firmware/system-load inspection and raw BAR reads.
- Risks: shared sample-rate policy is global through `mgr->sample_rate` and `ref_count_rate`; one stream can constrain all others; `snd_mixart_probe()` registers cards before firmware setup and cards are registered again after firmware setup in `mixart_hwdep.c`, so lifecycle expectations are subtle; pipe reference logic mixes playback/capture usage with monitoring usage and needs careful sequencing.
- Study notes: read this together with `mixart_core.c`; ALSA callbacks mostly marshal into mailbox commands rather than touching hardware directly.

## `sources/bpf-next/sound/pci/mixart/mixart.h`
- Purpose: main shared type/constant header for the miXart driver.
- Important symbols/configuration: manager state `struct mixart_mgr`; per-card state `struct snd_mixart`; `struct mixart_stream`, `struct mixart_pipe`, `struct mixart_uid`; stream/PCM constants like `MIXART_PLAYBACK_STREAMS`, `MIXART_CAPTURE_STREAMS`, `MIXART_PCM_ANALOG`, `MIXART_PCM_DIGITAL`.
- Dependencies: ALSA PCM types, Linux mutex/IRQ types, PCI-visible DMA buffers through `struct snd_dma_buffer`.
- Integration role: defines the in-memory contract shared by `mixart.c`, `mixart_core.c`, `mixart_hwdep.c`, and `mixart_mixer.c`, especially manager-global synchronization and per-stream bookkeeping used by IRQ updates.
- Notable design choices: one `mixart_mgr` owns PCI resources, mailbox state, firmware state, and up to four ALSA cards; `buffer_id` bitfields encode card/PCM/capture/substream identity for timer notifications.
- Risks: manager aggregates a lot of mutable global state (`pending_event`, `msg_fifo`, `sample_rate`, `ref_count_rate`, mixer state) with several mutexes; correctness depends on consistent locking discipline across files.
- Study notes: understand this header first; most later code becomes readable once the manager/card/pipe/stream relationships are clear.

## `sources/bpf-next/sound/pci/mixart/mixart_core.c`
- Purpose: low-level mailbox transport and IRQ handling between the host driver and miXart embedded firmware.
- Important symbols/configuration: message frame constants (`MSG_TYPE_*`, `MSG_DESCRIPTOR_SIZE`, `MSG_TIMEOUT_JIFFIES`); helpers `retrieve_msg_frame()`, `get_msg()`, `send_msg()`; exported send APIs `snd_mixart_send_msg*()`; IRQ handlers `snd_mixart_interrupt()` and `snd_mixart_threaded_irq()`.
- Dependencies: BAR access macros from `mixart_hwdep.h`, message IDs/structs from `mixart_core.h`, manager synchronization from `mixart.h`, ALSA for period callbacks.
- Integration role: every higher-level control path in `mixart.c`, `mixart_hwdep.c`, and `mixart_mixer.c` goes through this file to talk to firmware; threaded IRQ also translates timer notifications into ALSA `snd_pcm_period_elapsed()` calls.
- Data handling: descriptors and payloads are stored in shared mailbox RAM; responses are endian-swapped on little-endian hosts; nonblocking command responses are drained through a local FIFO and `snd_mixart_process_msg()`.
- Concurrency model: `mgr->msg_lock` serializes request/response mailbox use, `mgr->lock` serializes threaded interrupt processing, and `pending_event` plus `msg_sleep` implement one outstanding blocking wait.
- Risks: only one blocking message/notification may be pending at a time by design; FIFO overflow checks for `msg_fifo` are not visible; payload copy in `send_msg()` assumes 4-byte alignment and size multiple-of-4; message demultiplexing relies on exact firmware behavior.
- Study notes: the timer notification path in `snd_mixart_threaded_irq()` is the key runtime loop for PCM progress accounting.

## `sources/bpf-next/sound/pci/mixart/mixart_core.h`
- Purpose: protocol header for miXart firmware messaging, with message IDs, mailbox payload structs, clock/stream/mixer request formats, and exported core APIs.
- Important symbols/configuration: `enum mixart_message_id`; `struct mixart_msg`; protocol structs for connector enumeration, stream group creation/deletion, stream state, timer notify, clock properties, stage format, audio level controls.
- Dependencies: `mixart_uid` and constants from `mixart.h`; mailbox offsets/macros are elsewhere in `mixart_hwdep.h`.
- Integration role: acts as the ABI layer between host driver code and embedded board firmware; all higher-level operations are serialized into these packed structures.
- ABI details: most structs are `__packed`; many fields are fixed-width `u32/u64`; several values are encoded as IEEE-754 bit patterns instead of native floats (`MIXART_FLOAT_*` constants).
- Risks: protocol correctness is brittle because fields, counts, and endianness must exactly match firmware expectations; several comments note “could be an array” while code only uses count 1, so future extension is constrained by current assumptions.
- Study notes: use this as a reference when reading send paths in `mixart.c`, `mixart_hwdep.c`, and `mixart_mixer.c`; it is the clearest map of firmware capabilities.

## `sources/bpf-next/sound/pci/mixart/mixart_hwdep.c`
- Purpose: firmware loading and initial board discovery/setup for miXart, including Xilinx/ELF downloads, connector enumeration, physical I/O enumeration, and post-firmware PCM/mixer creation.
- Important symbols/configuration: `mixart_wait_nice_for_register_value()`, ELF parser `mixart_load_elf()`, discovery helpers `mixart_enum_connectors()` and `mixart_enum_physio()`, firmware stage loader `mixart_dsp_load()`, public entry `snd_mixart_setup_firmware()`.
- Dependencies: firmware API, raw I/O helpers from `mixart_hwdep.h`, mailbox APIs from `mixart_core.c`, mixer/PCM creation from `mixart_mixer.c` and `mixart.c`.
- Integration role: turns a probed PCI manager into a usable audio device by pushing three firmware images (`miXart8.xlx`, `miXart8.elf`, `miXart8AES.xlx`), initializing mailbox communication, discovering connector UIDs, then creating/registering ALSA devices consistent with detected board type.
- Firmware flow: motherboard Xilinx must reach status 4, ELF must load and start, flow table DMA address is then published, daughterboard presence/type is polled, and AES daughterboard Xilinx is optionally loaded.
- Hardware discovery: enumerated connector UIDs are stored into per-card `pipe_*` structs; physical analog I/O UIDs are stored separately for mixer-level commands.
- Risks: loader logic is tightly coupled to pseudo-register status codes and hard-coded memory offsets; ELF parsing trusts firmware layout beyond basic magic/program-header checks; this file registers cards after firmware setup even though the probe path already created cards, so lifecycle sequencing deserves care when tracing errors.
- Study notes: this is the entry point for understanding why `mixart.c` can later treat connector and pipe UIDs as pre-populated firmware-owned objects.

## `sources/bpf-next/sound/pci/mixart/mixart_hwdep.h`
- Purpose: low-level hardware access and board-register definition header for miXart.
- Important symbols/configuration: endian-aware `readl_be/writel_be/readl_le/writel_le`; BAR access macros `MIXART_MEM()` and `MIXART_REG()`; daughterboard type constants; BAR sizes; pseudo-register offsets; mailbox FIFO offsets; interrupt register offsets/masks.
- Dependencies: `sound/hwdep.h` and architecture raw I/O primitives.
- Integration role: supplies the physical register map consumed by mailbox core and firmware loader code; without this header the rest of the driver has no MMIO vocabulary.
- ABI/hardware relevance: mailbox stacks, frame sizes, pseudo-register status locations, and reset/interrupt registers are all defined here, so this file is central to any board-level reverse engineering.
- Risks: all offsets are hard-coded; mistakes here would silently corrupt mailbox traffic or firmware staging; the helper macros assume BARs were mapped and sized correctly earlier in probe.
- Study notes: pair this with `mixart_core.c` to understand mailbox ring movement and with `mixart_hwdep.c` to understand firmware status polling.

## `sources/bpf-next/sound/pci/mixart/mixart_mixer.c`
- Purpose: ALSA mixer/control implementation for miXart analog, digital, and monitoring paths.
- Important symbols/configuration: large lookup tables `mixart_analog_level[]` and `mixart_digital_level[]`; update helpers `mixart_update_analog_audio_level()`, `mixart_update_playback_stream_level()`, `mixart_update_capture_stream_level()`, `mixart_update_monitoring()`; control factory `snd_mixart_create_mixer()`.
- Dependencies: mailbox protocol/message APIs, mixer state fields from `struct snd_mixart`, ALSA control/TLV APIs.
- Integration role: translates ALSA kcontrol operations into firmware level-setting messages against physical I/O, stream outputs, capture connectors, and monitoring mixer paths.
- Mixer model: analog master controls use physical-I/O level commands; per-stream digital controls use stream-level messages; monitoring controls manipulate connector output-monitor settings and may allocate/release monitoring-only pipes.
- Concurrency: all get/put paths serialize on `mgr->mixer_mutex`, separate from PCM setup and mailbox locks.
- Risks: `mixart_monitor_vol_put()` stores monitoring volume as boolean (`!!`) instead of preserving the requested 0..255 range, which looks suspicious from the visible code; monitoring pipe allocation/release is interwoven with control toggles and can affect resource lifetime unexpectedly.
- Study notes: if behavior looks wrong in userspace mixer controls, inspect the static dB tables and the mapping between ALSA control values and firmware float-bit constants.

## `sources/bpf-next/sound/pci/mixart/mixart_mixer.h`
- Purpose: small export header for mixer helpers used by other mixart translation units.
- Important symbols/configuration: declarations for `mixart_update_playback_stream_level()`, `mixart_update_capture_stream_level()`, and `snd_mixart_create_mixer()`.
- Dependencies: implicit dependency on `struct snd_mixart` and `struct mixart_mgr` from `mixart.h`.
- Integration role: allows PCM and firmware-setup code to invoke mixer programming without depending on `mixart_mixer.c` internals.
- Risks: none by itself; very thin surface.
- Study notes: useful only as the cross-file linkage point.

## `sources/bpf-next/sound/pci/nm256/Makefile`
- Purpose: Kbuild fragment for the ALSA `nm256` PCI driver.
- Important symbols/configuration: `snd-nm256-y := nm256.o`; module gate `obj-$(CONFIG_SND_NM256) += snd-nm256.o`.
- Dependencies: Kbuild plus `CONFIG_SND_NM256`.
- Integration role: marks `nm256.o` as a single-object ALSA PCI module, unlike the multi-object mixart build.
- Risks: none visible here.
- Study notes: this file is only build metadata; no behavioral information is exposed in the provided prompt.
