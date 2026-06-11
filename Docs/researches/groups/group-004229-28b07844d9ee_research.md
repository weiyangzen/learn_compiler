## `sources/bpf-next/sound/isa/es18xx.c`
- ALSA ISA driver for ESS AudioDrive ES18xx-family cards; owns chip detect/reset, DSP+mixer register access, PCM/capture engines, mixer controls, ISA/PnP probing, and PM hooks.
- Core state is `struct snd_es18xx`; capability bits (`ES18XX_*`) gate behavior by chip version. Low-level I/O helpers split DSP regs (`snd_es18xx_write/read/bits`) from mixer regs (`snd_es18xx_mixer_*`), with spinlocks around register paths.
- PCM path exposes one or two playback substreams plus one capture stream depending on `ES18XX_PCM2`; rate constraints come from `new_clocks` vs `old_clocks`, and duplex/channel restrictions are enforced in `*_open` and `*_hw_params`. IRQ handler demuxes Audio1/Audio2/MPU/hardware-volume events and calls ALSA period/ctl notifications.
- Mixer layer is heavily table-driven via `ES18XX_SINGLE/DOUBLE`; chip/version-specific controls are appended in `snd_es18xx_mixer()`. Probe flow is `snd_es18xx_new_device()` -> `snd_es18xx_probe()` -> `snd_es18xx_initialize()`, then PCM/mixer/OPL3/MPU registration.
- Risks/study notes: many hardware quirks are documented inline and encoded as capability/version branches; 16-bit DMA is explicitly noted broken, pop suppression is disabled by default, and several register meanings are datasheet-contested. Good file to study for old ALSA ISA patterns plus direct ISA/PnP coexistence.

## `sources/bpf-next/sound/isa/galaxy/Makefile`
- Build wiring for Aztech Galaxy ISA drivers.
- Produces two modules, `snd-azt1605.o` and `snd-azt2316.o`, each backed by a thin chip-specific wrapper plus shared `galaxy.c` inclusion.
- Integration role is simple Kbuild selection via `CONFIG_SND_AZT1605` / `CONFIG_SND_AZT2316`; there is no separate common object, so `galaxy.c` is compiled twice under different macro sets.

## `sources/bpf-next/sound/isa/galaxy/azt1605.c`
- Chip wrapper for AZT1605; defines board identity strings, DSP version expectations (`2.1`), 24-bit config-register layout, and then includes shared implementation from `galaxy.c`.
- Important config bits describe SB base, MPU base/enable, gameport, CD-ROM interface selection, SB/MPU IRQ routing, WSS base/enable, and CD IRQ/DMA fields; `GALAXY_CONFIG_MASK` marks preserved board-specific bits.
- Integration role is compile-time specialization: `galaxy.c` uses these macros to validate module params and program the card. Risks: behavior depends on correct macro contract with the included common file; changing bit definitions here changes runtime programming semantics everywhere in the shared code.

## `sources/bpf-next/sound/isa/galaxy/azt2316.c`
- Same wrapper pattern as `azt1605.c`, but for AZT2316 with DSP version `3.1` and a 32-bit configuration register.
- Adds richer config space: SB DMA selection, CD address and interface type, separate 8/16-bit CD DMA fields, wider MPU/CD IRQ choices, and a broader `GALAXY_CONFIG_MASK`.
- Integration role is again compile-time parameterization of `galaxy.c`. Study note: differences from AZT1605 explain the `#ifdef AZT1605` / `#ifdef AZT2316` branches in shared code, especially MPU IRQ validation and config serialization width.

## `sources/bpf-next/sound/isa/galaxy/galaxy.c`
- Shared Aztech Galaxy driver body; handles module params, SB DSP probing, WSS mode/config, board config-port programming, ALSA WSS/MPU/OPL3 device creation, and ISA driver registration.
- `snd_galaxy_match()` is the main policy layer: it validates user-supplied ports/IRQs/DMAs, translates them into `config[]` and `wss_config[]`, enforces duplex and MPU constraints, and warns when optional MPU/FM are omitted.
- Hardware bring-up uses simple SB DSP helpers (`dsp_reset`, `dsp_get_version`, `dsp_command`) to confirm Galaxy firmware version and switch between SB8 and WSS modes. `galaxy_set_config()` writes the chip-specific config register width defined by the wrapper.
- Runtime audio is delegated to existing ALSA subsystems: `snd_wss_create/pcm/mixer/timer`, `snd_mpu401_uart_new`, and `snd_opl3_*`. Private cleanup restores WSS/config register state on card free.
- Risks/study notes: shared implementation is macro-driven and not type-safe; misdefined wrapper macros silently corrupt config programming. Also note the explicit AZT1605 reset-after-mode-switch quirk and strict parameter validation instead of auto-detection.

## `sources/bpf-next/sound/isa/gus/Makefile`
- Kbuild for the Gravis UltraSound family.
- Defines shared library object `snd-gus-lib.o` from the core GF1/InterWave support files, then links board-specific frontends (`gusclassic`, `gusextreme`, `gusmax`, `interwave`, `interwave-stb`) against it.
- Integration role: exposes a reusable internal library within ALSA ISA GUS drivers; `interwave-stb` is a thin variant of `interwave.c`.

## `sources/bpf-next/sound/isa/gus/gus_dma.c`
- Implements GF1 DRAM DMA queueing and interrupt-driven transfer chaining for PCM and synth clients.
- Key pieces are `snd_gf1_dma_program()` for hardware programming, `snd_gf1_dma_next_block()` for priority selection (PCM before synth), `snd_gf1_dma_interrupt()` for completion/ack/restart, and `snd_gf1_dma_transfer_block()` for enqueueing.
- Depends on GF1 register helpers from `gus_io.c`, ALSA ISA DMA helpers, and shared `struct snd_gus_card` queue state protected by `dma_lock` and `dma_mutex`.
- Integration role: shared service used by PCM upload logic and synth sample loading; `snd_gf1_dma_init/done/suspend` manage handler installation and queue teardown.
- Risks/study notes: address translation differs for 8-bit vs 16-bit ISA DMA and enhanced mode; bad alignment or teardown races would manifest as broken sample uploads. The queue is manually managed with heap-allocated blocks and callback-based completion.

## `sources/bpf-next/sound/isa/gus/gus_dram.c`
- User-buffer DRAM/ROM read-write helpers for GUS memory access.
- `snd_gus_dram_write()` / `snd_gus_dram_read()` chunk copies through a 256-byte stack buffer; InterWave paths use bulk `insb/outsb` with `SNDRV_GF1_GB_MEMORY_CONTROL`, while legacy GF1 falls back to bytewise `snd_gf1_poke/peek`.
- Depends on low-level GF1 memory-address helpers and usercopy APIs; spinlock coverage only wraps the port programming/data burst portions.
- Integration role: backend for procfs memory dumps and any user-visible DRAM access tooling.
- Risks/study notes: partial copies return `-EFAULT`; legacy bytewise path is slow. ROM/RAM selection is explicit and must be restored correctly on InterWave.

## `sources/bpf-next/sound/isa/gus/gus_io.c`
- Low-level GF1/InterWave register and DRAM I/O primitives, including address packing/unpacking for enhanced vs legacy modes.
- Exposes raw and locked variants of 8/16-bit register access, AdLib writes, DRAM byte access, and voice address encode/decode (`snd_gf1_write_addr/read_addr`).
- `snd_gf1_select_active_voices()` also derives playback frequency from active voice count, reflecting GF1 hardware’s voice-count/rate tradeoff.
- Integration role: foundational utility layer used by almost every GUS source file; exported later in `gus_main.c`.
- Risks/study notes: address bit layout is hardware-specific and easy to break; many helpers assume the caller selected the correct voice/page context. The explicit memory barriers and duplicated locked/unlocked APIs are central to correctness.

## `sources/bpf-next/sound/isa/gus/gus_irq.c`
- Top-level GF1 interrupt dispatcher.
- Reads `reg_irqstat`, loops up to 100 times draining pending sources, and fans out to MIDI in/out, per-voice wave/volume IRQs, timers, and DMA read/write handlers.
- Voice IRQ handling walks the chip’s voice IRQ register until quiescent, tracks already-serviced voices to avoid duplicate handling, and force-stops “lost” voices that are no longer marked in use.
- Integration role: installed by board drivers as the shared IRQ backend; debug builds also expose per-source statistics via procfs (`gusirq`).
- Risks/study notes: nested handler correctness depends on other modules setting default/custom callbacks properly; returning `IRQ_NONE` after loop exhaustion can hide partially handled storms.

## `sources/bpf-next/sound/isa/gus/gus_main.c`
- Core GUS object lifecycle and board-agnostic initialization layer.
- `snd_gus_create()` allocates `struct snd_gus_card`, requests I/O/IRQ/DMA resources, initializes register pointers and locking, and registers a low-level ALSA device. `snd_gus_initialize()` then performs version/memory detection, DMA/IRQ latch setup, and GF1 start.
- Contains joystick mixer control, memory detection for plain GF1 cards, DMA/IRQ latch programming (`snd_gus_init_dma_irq()`), version classification into Classic/MAX/ACE/Extreme flags, and PM suspend/resume entry points.
- Also exports the internal symbol surface for the rest of ALSA (`snd_gf1_*`, `snd_gus_*`), making this file the library boundary for GUS board drivers.
- Risks/study notes: resource management is old-style manual ISA ownership, not devm; negative IRQ encoding is later used by some frontends; card identity flags drive many cross-file behavior branches.

## `sources/bpf-next/sound/isa/gus/gus_mem.c`
- On-card DRAM allocator for GF1 sample/storage memory.
- Maintains an ordered doubly linked list of `snd_gf1_mem_block` allocations, supports shared allocations via `share_id`, and searches 8-bit or 16-bit bank layouts with alignment constraints in `snd_gf1_mem_find()`.
- `snd_gf1_mem_init()` seeds reserved regions such as InterWave LFO space and the default voice sample; `snd_gf1_mem_done()` frees the allocation list.
- Integration role: shared by PCM upload, synth/sample loaders, and proc/debug tooling.
- Risks/study notes: returned shared allocation path increments refcount but returns `NULL`, so callers must understand that convention. Allocation search is simple first-fit across bank boundaries and depends on precomputed bank sizes being accurate.

## `sources/bpf-next/sound/isa/gus/gus_mem_proc.c`
- Procfs exposure of GUS DRAM and ROM banks as readable data entries.
- `snd_gf1_mem_proc_init()` creates `gus-ram-N` and `gus-rom-N` entries for present banks, backed by `snd_gus_dram_read()` and small `gus_proc_private` descriptors.
- Depends on the memory-bank metadata established by detection/init and on ALSA info-entry APIs.
- Integration role is diagnostic/debug access rather than runtime audio.
- Risks/study notes: `priv->address`/`size` are stored but the read callback currently uses `pos` directly, so interpretation depends on ALSA info layer bounding reads by `entry->size`.

## `sources/bpf-next/sound/isa/gus/gus_mixer.c`
- Mixer/control support for native GF1 latch bits and optional ICS2101 external mixer chips.
- `GF1_SINGLE` and `ICS_DOUBLE` generate ALSA controls. Non-ICS cards expose simple switch bits from `mix_cntrl_reg`; ICS cards expose stereo gain registers stored in `gus->gf1.ics_regs` and written through `MIXCNTRLPORT/MIXDATAPORT`.
- `snd_gf1_new_mixer()` selects the correct control set, annotates mixer component names, and suppresses some controls for ESS-based GUS Extreme variants.
- Integration role: board drivers call this after core init to add synthesizer-side controls alongside codec mixers.
- Risks/study notes: ICS left/right channel flipping is hardware-revision-specific (`ics_flipped`); mixer naming is later rewritten by board-specific frontends, so follow-on control renames matter.

## `sources/bpf-next/sound/isa/gus/gus_pcm.c`
- Implements GF1 “PCM” support using synthesizer voices plus DRAM uploads for playback, and native GF1 record DMA for capture on supported boards.
- `struct gus_pcm_private` tracks reserved voices, on-card memory, buffer geometry, DMA in-flight count, and final ramped volume state. Playback writes audio into GF1 DRAM via DMA or poke path, then drives one or two voices with loop/end/ramp IRQs to emulate continuous PCM.
- Important routines: `snd_gf1_pcm_playback_hw_params()` reserves memory and voices; `snd_gf1_pcm_trigger_up()` programs voice registers; `snd_gf1_pcm_interrupt_wave()` advances period boundaries; `snd_gf1_pcm_capture_*()` configure record DMA and restart each period from the DMA-read IRQ handler.
- Depends heavily on `gus_dma`, `gus_mem`, `gus_reset`, `gus_io`, and ALSA PCM APIs. `snd_gf1_pcm_new()` creates the ALSA PCM device, buffers, and volume control.
- Risks/study notes: playback is noninterleaved and uses a custom copy/fill path tied to on-card DRAM; capture only supports 8-bit formats here. There is substantial state coupling between voice IRQs, DMA completion, and runtime buffer geometry.

## `sources/bpf-next/sound/isa/gus/gus_reset.c`
- GF1 reset/start/stop path plus default interrupt-handler installation and voice allocation/free logic.
- `snd_gf1_set_default_handlers()` assigns no-op/ack handlers for MIDI, timers, DMA, and per-voice callbacks. `snd_gf1_hw_start()` performs chip reset, enhanced-mode setup, voice/LFO initialization, default sample setup, and final IRQ/DAC enable.
- Voice lifecycle is centralized in `snd_gf1_alloc_voice()` / `snd_gf1_free_voice()` with simple first-fit allocation across 32 hardware voices and special accounting for PCM-reserved voices.
- Integration role: used by main init, suspend/resume, PCM, synth, and IRQ code; it is the authoritative place for bringing the GF1 back to a known state.
- Risks/study notes: stop paths intentionally ramp voices down outside interrupt context to avoid clicks. Many functions mix hardware reset with software bookkeeping; resume carefully preserves software state by using `snd_gf1_hw_start(..., false)`.

## `sources/bpf-next/sound/isa/gus/gus_tables.h`
- Header for static GF1 lookup tables; only `snd_gf1_atten_table` is actually instantiated here under `__GUS_TABLES_ALLOC__`.
- External declaration mode lets one C file own storage (`gus_volume.c`) while others reference it.
- Integration role is purely numeric support for volume/frequency math; the commented-out scale table shows historical unused data.
- Study note: because storage depends on a macro include pattern, include discipline matters to avoid duplicate definitions.

## `sources/bpf-next/sound/isa/gus/gus_timer.c`
- Implements two ALSA timers backed by GF1 AdLib-style hardware timers.
- Timer 1 and Timer 2 use different resolutions (`80us`, `320us`), program GF1 timer registers plus AdLib control writes, and raise ALSA timer interrupts from GF1 IRQ callbacks.
- `snd_gf1_timers_init()` lazily creates timer devices and installs timer IRQ handlers; `snd_gf1_timers_done()` and `snd_gf1_timers_resume()` manage teardown/resume.
- Integration role: optional card timers exposed through ALSA timer infrastructure.
- Risks/study notes: timer start/stop directly mutate `gus->gf1.timer_enabled`, which is also used by default interrupt handlers and resume logic.

## `sources/bpf-next/sound/isa/gus/gus_uart.c`
- RawMIDI/UART support for the GF1 MIDI interface.
- Defines RX/TX interrupt handlers, UART reset/open/close/trigger operations, and the ALSA rawmidi device constructor `snd_gf1_rawmidi_new()`.
- Depends on helper macros/functions from `sound/gus.h` (`snd_gf1_uart_stat/get/put/cmd`) and on `uart_cmd_lock` to serialize command/status changes.
- Integration role: board drivers enable it when the card exposes usable MIDI UART; suspend/resume restores handler state and command bits if streams were active.
- Risks/study notes: output trigger includes a polling wait to avoid FIFO lockups; input path explicitly handles framing and overrun counters. Correct handler installation/removal is important because IRQ dispatch is callback-driven.

## `sources/bpf-next/sound/isa/gus/gus_volume.c`
- Numeric helpers for converting ALSA-style linear volume and playback frequency into GF1 hardware formats.
- Owns the actual `snd_gf1_atten_table` definition by including `gus_tables.h` with `__GUS_TABLES_ALLOC__`, and exports it for the synth module.
- `snd_gf1_lvol_to_gvol_raw()` computes GF1 exponent/mantissa volume encoding; `snd_gf1_translate_freq()` converts fixed-point playback rate against `gus->gf1.playback_freq`.
- Integration role is support math for PCM/synth volume and pitch programming.
- Risks/study notes: many older helper routines are compiled out; only the exported attenuation table and two conversion functions are live here.

## `sources/bpf-next/sound/isa/gus/gusclassic.c`
- Frontend ISA driver for Gravis UltraSound Classic/ACE-style cards using the shared GF1 core.
- Handles module params, legacy auto-selection of IRQ/DMA/port, classic reset-based detection, core `snd_gus_create()`/`snd_gus_initialize()` flow, mixer/PCM/rawmidi creation, and card registration.
- `snd_gusclassic_create()` allows auto-probing across classic ports; `snd_gusclassic_detect()` just validates the reset register behavior before deeper initialization.
- Integration role: thin board wrapper over `snd-gus-lib`.
- Risks/study notes: detection rejects MAX/Extreme-class boards after init by inspecting flags set in core version logic; longname composition assumes shared core already populated identity strings.

## `sources/bpf-next/sound/isa/gus/gusextreme.c`
- Frontend for the hybrid Gravis UltraSound Extreme, combining ESS ES1688 codec logic with a GF1 synthesizer core.
- Defines `struct snd_gusextreme` holding embedded ES1688 state plus `snd_gus_card *`; separately probes/configures the codec (`snd_es1688_create`) and GF1 (`snd_gus_create`), then uses `snd_gusextreme_enable_gf1()` to route ES1688 hardware so GF1 registers become accessible.
- Builds two audio stacks on one card: ES1688 PCM/mixer/MPU/OPL3 for codec functions, plus optional GF1 PCM/mixer on top of the synth core. Mixer control names are rewritten so ES1688 AUX/master controls reflect synth semantics.
- Depends on external ALSA ES1688 support and shared GUS core; PM resume must reset ES1688 first, then re-enable GF1 routing, then resume GUS.
- Risks/study notes: GF1 enable sequence is reverse-engineered and port-bit-dependent; this file is a good example of board-specific glue between two independent chip drivers.

## `sources/bpf-next/sound/isa/gus/gusmax.c`
- Frontend for GUS MAX, pairing GF1 synth hardware with a WSS codec on a shared IRQ/DMA arrangement.
- `struct snd_gusmax` tracks both subdevices plus status-register addresses; a custom IRQ handler polls GF1 and WSS interrupt sources and dispatches both.
- `snd_gusmax_init()` programs the board routing latch (`MAXCNTRLPORT`) based on GF1 port and DMA widths, then shared init proceeds through `snd_gus_initialize()`, `snd_wss_create/pcm/mixer/timer`, optional GF1 PCM, and rawmidi.
- Mixer controls are renamed to map WSS AUXA/AUXB onto Synth/CD semantics, matching board wiring.
- Risks/study notes: IRQ is requested only once at the wrapper level even though GF1 was created with a negative IRQ; PM resume must restore the board latch before resuming codec and GF1.

## `sources/bpf-next/sound/isa/gus/interwave-stb.c`
- Minimal STB variant wrapper for InterWave.
- Defines `SNDRV_STB` and includes `interwave.c`, enabling STB-specific code paths such as TEA6330T tone-control/I2C support and different PnP IDs/driver names.
- Integration role is compile-time specialization without duplicating the common InterWave implementation.

## `sources/bpf-next/sound/isa/gus/interwave.c`
- Main frontend for AMD InterWave boards, with optional STB-specific TEA6330T support behind `SNDRV_STB`.
- Handles ISA and PnP probing, InterWave detection via writable version register behavior, memory/ROM bank discovery, board register restore, shared IRQ dispatch between GF1 and WSS codec, mixer customization, rawmidi enablement, and PM restore logic.
- Important pieces: `snd_interwave_detect_memory()` derives RAM bank sizes and ROM presence; `snd_interwave_probe()` wires shared IRQ, WSS codec, optional GF1 PCM, custom mixer names, and rawmidi; STB builds additionally expose a bit-banged I2C bus for `tea6330t`.
- Depends on the GUS core, ALSA WSS, optional PnP, and optional I2C/TEA6330T. `snd_interwave_init()` marks the card as codec/max/interwave capable and restores required compatibility/decode registers.
- Risks/study notes: memory layout restore on resume is nontrivial and reconstructs the InterWave memory config from detected bank sizes. The file mixes legacy ISA probing with PnP card flows and board-family-specific branding heuristics.

## `sources/bpf-next/sound/isa/msnd/Makefile`
- Kbuild manifest for the Turtle Beach MultiSound drivers.
- Builds shared `snd-msnd-lib.o` from `msnd.o` and `msnd_pinnacle_mixer.o`, then links `snd-msnd-pinnacle.o` or `snd-msnd-classic.o` based on config.
- Integration role mirrors the GUS layout: a shared library object plus small board-specific modules selected by `CONFIG_SND_MSND_PINNACLE` / `CONFIG_SND_MSND_CLASSIC`.
