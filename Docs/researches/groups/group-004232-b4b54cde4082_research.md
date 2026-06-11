## `sources/bpf-next/sound/isa/wavefront/wavefront_synth.c`
Purpose: ALSA low-level synth/firmware driver for Turtle Beach WaveFront/ICS2115 wavetable hardware. It handles firmware boot, command transport, sample/patch/program upload/download, status discovery, and the hwdep ioctl surface for user space control.

Important symbols/configuration: module params `wf_raw`, `fx_raw`, `debug_default`, `wait_usecs`, `sleep_interval`, `sleep_tries`, `ospath`, `reset_time`, `ramcheck_time`, `osrun_time` materially change boot/reset behavior and wait strategy. `wavefront_commands[]` is the protocol table for command opcode, fixed read/write sizes, and ACK semantics. `snd_wavefront_cmd()` is the central command engine. `munge_*`/`demunge_*` encode the device’s 7-bit-clean wire format. `wavefront_send_sample()`, `wavefront_send_patch()`, `wavefront_send_program()`, `wavefront_send_alias()`, `wavefront_send_multisample()` implement object downloads. `snd_wavefront_start()` and `snd_wavefront_detect()` drive probe/startup state.

Dependencies: heavy reliance on `sound/snd_wavefront.h` types/constants, raw ISA port I/O (`inb/outb/outw`), firmware loader API, ALSA hwdep, wait queues, and companion functions such as `snd_wavefront_fx_detect/start` and virtual MIDI helpers.

Integration role: this is the board-facing synth half of the WaveFront card stack. It exposes a user-accessible ioctl path (`WFCTL_LOAD_SPP`, `WFCTL_WFCMD`), updates in-kernel slot state caches (`sample_status`, `patch_status`, `prog_status`), and coordinates firmware/raw-state transitions with the rest of the card.

Risks: the command layer contains explicit hacks for variable-length multisample transfer and partial upload handling; protocol mistakes are easy to introduce. Several places cast struct fields or bitfields via raw pointer arithmetic, so layout/endian assumptions are fragile. Sample upload mixes user memory reads, padding, channel skipping, and direct port writes; malformed headers or unexpected hardware state can cause partial loads. Error handling is inconsistent in places, with special numeric returns like `1` and `3` representing protocol conditions.

Study notes: read this file as three layers: transport (`wavefront_wait/read/write/cmd`), encoding (`munge_*`), then high-level asset lifecycle. The reset path is important because “raw vs already booted” drives nearly all startup behavior. Comments document many hardware quirks and are part of the functional contract.

## `sources/bpf-next/sound/isa/wss/Makefile`
Purpose: builds the shared ALSA WSS support object.

Important symbols/configuration: `snd-wss-lib-y := wss_lib.o` defines the composite object; `obj-$(CONFIG_SND_WSS_LIB) += snd-wss-lib.o` binds it to Kconfig.

Dependencies: depends on `CONFIG_SND_WSS_LIB`.

Integration role: packages `wss_lib.c` as a reusable library module for ISA WSS/CS423x-style drivers.

Risks: minimal; changes here affect whether downstream drivers link the helper library at all.

Study notes: this is a standard kbuild aggregator, not a driver entry point.

## `sources/bpf-next/sound/isa/wss/wss_lib.c`
Purpose: common ALSA codec/PCM/timer/mixer support for CS4231/CS4232/CS4236/InterWave/AD1848-family WSS-compatible chips.

Important symbols/configuration: `freq_bits[]` and `rates[]` define the supported discrete sample clocks and rate constraints. `snd_wss_out/in`, `snd_cs4236_ext_out/in`, `snd_wss_mce_up/down` are the core register access and mode-change primitives. `snd_wss_probe()` detects chip variants; `snd_wss_create()` claims resources and initializes hardware. PCM flow is implemented by `snd_wss_*_open/prepare/trigger/pointer`, interrupt handling by `snd_wss_interrupt()`, timer support by `snd_wss_timer()`, and mixer controls by `snd_wss_mixer()` plus exported single/double control helpers.

Dependencies: ALSA core/PCM/timer/control APIs, ISA DMA APIs, raw port I/O, chip constants/macros from `sound/wss.h`, and kernel PM hooks.

Integration role: this is the reusable backend used by multiple legacy ISA drivers. It hides variant detection, resource bring-up, register caching, calibration/MCE sequencing, DMA programming, interrupt dispatch, and mixer/timer registration behind a single `struct snd_wss`.

Risks: MCE/calibration timing is hardware-sensitive and full of variant-specific branches; regressions here can break probe or cause noise/clicks. Register-cache correctness matters because many control paths write `chip->image[]` and assume it mirrors hardware. Single-DMA half-duplex behavior and InterWave exceptions are scattered through PCM and IRQ paths. Suspend/resume restores cached registers blindly except for select skips.

Study notes: follow the lifecycle `snd_wss_create()` -> `snd_wss_probe()` -> `snd_wss_init()` -> `snd_wss_pcm()/timer()/mixer()`. The chip differentiation logic in `snd_ad1848_probe()` and `snd_wss_probe()` is central to understanding later special cases.

## `sources/bpf-next/sound/last.c`
Purpose: late init helper that prints the enumerated ALSA card list to the kernel log.

Important symbols/configuration: `alsa_sound_last_init()` iterates `SNDRV_CARDS`, uses `snd_card_ref()`/`snd_card_unref()`, and prints either each `card->longname` or “No soundcards found.” Registered with `late_initcall_sync`.

Dependencies: ALSA core card registry and kernel initcall framework.

Integration role: informational only; it runs after device initialization to emit a final summary of detected ALSA devices.

Risks: no functional device control; only logging side effects.

Study notes: useful as a reference for ALSA card lifetime helpers, not for audio datapath behavior.

## `sources/bpf-next/sound/mips/Kconfig`
Purpose: Kconfig menu for ALSA MIPS-platform sound drivers.

Important symbols/configuration: `SND_MIPS` gates the menu. `SND_SGI_O2`, `SND_SGI_HAL2`, and `SND_N64` define the three platform drivers, each selecting `SND_PCM`; `SND_N64` is bool-only and requires built-in ALSA (`SND=y`).

Dependencies: platform symbols `MIPS`, `SGI_IP32`, `SGI_HAS_HAL2`, `MACH_NINTENDO64`.

Integration role: controls which MIPS audio drivers from this subtree are compiled and whether they are built-in or modular.

Risks: `SND_N64` being bool-only means no module unload path is expected; changing that would require code audit.

Study notes: use this with `sound/mips/Makefile` to map config symbols to concrete objects.

## `sources/bpf-next/sound/mips/Makefile`
Purpose: builds the ALSA MIPS sound drivers.

Important symbols/configuration: `snd-sgi-o2-y := sgio2audio.o ad1843.o`, `snd-sgi-hal2-y := hal2.o`, plus top-level `obj-$(CONFIG_...)` bindings for `snd-sgi-o2`, `snd-sgi-hal2`, and `snd-n64`.

Dependencies: Kconfig symbols from `sound/mips/Kconfig`.

Integration role: expresses that `ad1843.c` is a shared helper linked only into the SGI O2 driver, while HAL2 and N64 each stand alone.

Risks: object composition matters for symbol visibility and code reuse; moving `ad1843.o` would affect SGI O2 linkage.

Study notes: confirms `ad1843.c` is not a generic exported library in this tree slice.

## `sources/bpf-next/sound/mips/ad1843.c`
Purpose: low-level control library for the AD1843 codec used by SGI O2 audio.

Important symbols/configuration: `struct ad1843_bitfield` and the many `ad1843_*` descriptors encode register layout. `struct ad1843_gain` plus `ad1843_gain[]` model different gain/mute semantics. Core helpers are `ad1843_read_bits()`, `ad1843_write_bits()`, `ad1843_read_multi()`, `ad1843_write_multi()`. Public control/configuration entry points include `ad1843_get_gain_max()`, `ad1843_get_gain()`, `ad1843_set_gain()`, `ad1843_get_recsrc()`, `ad1843_set_recsrc()`, `ad1843_setup_dac()`, `ad1843_setup_adc()`, and `ad1843_init()`.

Dependencies: caller-provided `read`/`write` callbacks in `struct snd_ad1843`, ALSA PCM format enums, kernel timing/jiffies.

Integration role: abstracts raw AD1843 register programming away from the SGI O2 bus driver. The higher-level driver only needs to provide transport and can then use these routines for mixer and stream setup.

Risks: bitfield tables are the source of truth; any wrong offset/width silently corrupts unrelated fields. `ad1843_read_multi()` assumes all requested fields reside in one register but does not enforce that strongly. Sample-rate setup writes raw `framerate` values into clock registers without validation here; correctness depends on caller input.

Study notes: `ad1843_init()` mirrors the datasheet startup sequence and is the best entry point. Gain helpers encode mute-as-zero semantics for some controls, which the SGI mixer layer depends on.

## `sources/bpf-next/sound/mips/hal2.c`
Purpose: ALSA platform driver for SGI HAL2 audio hardware using HPC3 PBUS DMA and HAL2 indirect registers.

Important symbols/configuration: `struct snd_hal2` owns mapped register blocks and separate DAC/ADC `hal2_codec` state. `hal2_i_read32()/write16()/write32()/setbit16()/clearbit16()` implement indirect register access. `hal2_compute_rate()`, `hal2_set_dac_rate()`, and `hal2_set_adc_rate()` program the Bresenham clocks. `hal2_setup_*`, `hal2_start_*`, `hal2_stop_*`, and DMA descriptor allocation/free functions build the streaming engine. PCM uses `snd_pcm_indirect` with `*_ack()` transfer callbacks instead of direct DMA to user buffers. `hal2_probe()`/`hal2_create()` register the card and wire IRQ/resource state.

Dependencies: SGI HPC3/IP22 register definitions, DMA mapping APIs, ALSA PCM/control/platform-driver helpers, and constants from local `hal2.h`.

Integration role: full standalone ALSA driver for SGI HAL2 systems, providing one playback and one capture stream plus simple mixer controls for headphone output and mic gain.

Risks: the driver relies on noncoherent DMA buffers plus explicit syncs; missing sync points would corrupt audio. Descriptor rings are manually built and self-linked, so off-by-one mistakes would be severe. Rate selection is approximate and tied to 44.1/48 kHz master families. Resource cleanup is asymmetric in places: `hal2_create()` requests IRQ before detection and frees manually on some failures.

Study notes: the key architecture is “indirect register programming + PBUS DMA + ALSA indirect PCM.” The `HAL2_PBUS_DMACFG` comment documents hardware expectations, but the implementation ultimately writes a hardcoded magic value `0x8208844`.

## `sources/bpf-next/sound/mips/hal2.h`
Purpose: register/bitfield header for HAL2 audio hardware and its indirect register protocol.

Important symbols/configuration: status/revision bits (`H2_ISR_*`, `H2_REV_*`), indirect-address encoding (`H2_IAR_*`), DMA port enable/endian bits, codec control register addresses (`H2I_DAC_C1/C2`, `H2I_ADC_C1/C2`), Bresenham clock register addresses, and C structs mapping the memory-mapped control/AES/volume/synth register banks.

Dependencies: included by `hal2.c`; depends only on Linux integer types.

Integration role: defines the entire HAL2 ABI surface used by the driver, including register addresses, field encodings, and MMIO struct layouts.

Risks: this header is effectively hardware specification turned into C macros. Any field error propagates directly into programming sequences in `hal2.c`.

Study notes: use it alongside `hal2_i_*` helpers. The indirect register scheme is central: writes preload `idr0..idr3` then commit through `iar`, while reads iterate read-back indexes.

## `sources/bpf-next/sound/mips/sgio2audio.c`
Purpose: ALSA driver for SGI O2 workstation audio, built around MACE audio DMA rings and the AD1843 codec helper.

Important symbols/configuration: `struct snd_sgio2audio` holds the AD1843 transport, three DMA channels, and coherent ring memory. `read_ad1843_reg()`/`write_ad1843_reg()` provide the callback transport consumed by `ad1843.c`. Mixer controls delegate almost entirely to `ad1843_get/set_gain()` and `ad1843_get/set_recsrc()`. Audio transfer is pseudo-DMA over MACE ring buffers via `snd_sgio2audio_dma_pull_frag()` and `snd_sgio2audio_dma_push_frag()`. Three per-channel IRQ handlers service capture, playback, and error restart. `snd_sgio2audio_pcm_prepare()` programs AD1843 DAC/ADC formats before channel start.

Dependencies: MIPS IP32/MACE register blocks and IRQs, ALSA PCM/control/card APIs, DMA coherent memory, and the local AD1843 helper API.

Integration role: full ALSA platform driver exposing two playback PCMs (DAC1 and DAC2) plus one capture stream, with codec mixer controls layered atop AD1843 primitives.

Risks: ring-buffer code depends on fixed packing of left/right 24-bit samples into 64-bit slots and manual pointer wrapping. Error ISR simply stops and restarts DMA, which may mask underlying faults but risks audible glitches. Hardware is programmed as `SNDRV_PCM_FORMAT_S16_LE` internally while ALSA-facing PCM advertises `S16_BE`; the conversion is effectively in the ring pack/unpack path and is easy to misread.

Study notes: separate the design into codec control (`ad1843_*`) and transport (`mace->perif.audio.*`). The three hardware channels are not generic PCM substreams; channel 0 is capture, 1/2 are playback.

## `sources/bpf-next/sound/mips/snd-n64.c`
Purpose: built-in ALSA playback driver for Nintendo 64 audio interface hardware.

Important symbols/configuration: `struct n64audio` owns AI/MI register bases, a private coherent ring buffer, and single-channel PCM state. `n64audio_push()` feeds the hardware’s double-buffered DMA engine from that private ring. `n64audio_isr()` acknowledges MI AI interrupts, advances `pos`, notifies ALSA, and queues the next period. `hw_rule_period_size()` enforces a non-power-of-two period-size rule to avoid documented DMA errata. `n64audio_pcm_prepare()` derives AI DAC/bitclock divisors from `runtime->rate`.

Dependencies: platform MMIO resources, MI/AI register interface, ALSA PCM/card APIs, DMA coherent memory, and platform IRQ registration.

Integration role: standalone playback-only ALSA driver for N64, with one PCM device and no mixer. The private ring buffer exists solely to absorb the hardware’s “one period behind” double buffering while keeping ALSA’s pointer model sane.

Risks: hardware timing assumptions are explicit: IRQ fires a period late, the core only tolerates one-period distance, and the workaround depends on keeping two hardware buffers queued. The period-size constraint is subtle and tied to DMA alignment behavior. There is no remove callback and the driver is intentionally built-in only.

Study notes: this file is short but very hardware-specific. The comments around `n64audio_push()` and `hw_rule_period_size()` explain most of the non-obvious design.

## `sources/bpf-next/sound/oss/dmasound/Kconfig`
Purpose: legacy OSS dmasound Kconfig for Atari, Amiga, and Q40 internal audio support.

Important symbols/configuration: `DMASOUND_ATARI`, `DMASOUND_PAULA`, `DMASOUND_Q40` each depend on the matching platform plus `SOUND`, select the umbrella `DMASOUND`, and present module-capable prompts. `DMASOUND` itself selects `SOUND_OSS_CORE`.

Dependencies: legacy OSS sound stack and platform symbols.

Integration role: config entry point for old non-ALSA DMA sound drivers under `sound/oss/dmasound`.

Risks: enabling these drivers pulls in OSS core compatibility rather than ALSA-native paths.

Study notes: unlike modern ALSA Kconfig, this is centered around a shared umbrella symbol with platform-specific frontends.

## `sources/bpf-next/sound/oss/dmasound/Makefile`
Purpose: kbuild rules for legacy OSS DMA sound drivers.

Important symbols/configuration: each platform target links `dmasound_core.o` plus the platform implementation object: Atari, Paula, or Q40.

Dependencies: the corresponding `CONFIG_DMASOUND_*` symbols.

Integration role: expresses the shared-core-plus-platform-slice structure of the dmasound subsystem.

Risks: object composition implies most common logic lives in `dmasound_core.o`, which is not present in this prompt; platform files here depend heavily on that shared state.

Study notes: useful for understanding why `dmasound_atari.c` references many globals and helper entry points declared in `dmasound.h`.

## `sources/bpf-next/sound/oss/dmasound/dmasound.h`
Purpose: shared header for the legacy OSS dmasound subsystem, defining device numbers, global driver state, machine callbacks, translation hooks, queue state, and helper macros.

Important symbols/configuration: OSS minor constants `SND_DEV_*`; `MACHINE`, `SETTINGS`, `TRANS`, and `struct sound_settings` define the subsystem’s pluggable architecture. `struct sound_queue` is the core queue/ring abstraction for playback/capture. Config-dependent buffer limits (`MIN_BUFFERS`, `MAX_BUFSIZE`, etc.) are set here. `IOCTL_IN/OUT` and `ioctl_return()` wrap OSS ioctl argument handling.

Dependencies: Linux types, user access helpers, module struct, and configuration symbols for platform selection.

Integration role: this is the contract between shared dmasound core and each platform implementation. Platform files fill in a `MACHINE` instance and use globals like `dmasound` and `write_sq`.

Risks: extensive global mutable state and callback tables make ordering and locking important. The queue semantics are nontrivial and platform-specific, especially `active` meaning different things on different machines.

Study notes: read this before any platform file; it explains the architectural model and many otherwise opaque globals/macros.

## `sources/bpf-next/sound/oss/dmasound/dmasound_atari.c`
Purpose: legacy OSS DMA sound implementation for Atari TT and Falcon hardware, including format conversion, DMA queue feeding, IRQ handling, mixer/ioctl behavior, and platform-specific `MACHINE` definitions.

Important symbols/configuration: translation functions `ata_ct_*` and `ata_ctx_*` convert from user formats into hardware-ready frames, with “x” variants handling sample-rate expansion. `TTInit()`/`FalconInit()` choose nearest hardware rate, configure DMA mode, and select normal vs expanding translation tables. `AtaPlay()`, `AtaPlayNextFrame()`, and `AtaInterrupt()` implement the queue/DMA scheduler around `write_sq`. Mixer support is split across `AtaMixerIoctl()`, `TTMixerIoctl()`, and `FalconMixerIoctl()`. `machTT` and `machFalcon` populate the subsystem callback table consumed by the shared core.

Dependencies: Atari platform registers (`tt_dmasnd`, `st_mfp`, YM, microwire), OSS soundcard ioctls, shared dmasound globals/types from `dmasound.h`, and low-level helpers from the unseen `dmasound_core.c`.

Integration role: platform backend for the shared OSS dmasound core. It provides memory allocation, IRQ init/cleanup, hardware init/silence, format/volume/tone/gain control, playback kick logic, mixer ioctl handling, and state reporting.

Risks: conversion code is large, duplicated by format, and very stateful (`expand_bal`, `expand_data`), so subtle bugs would be format/rate dependent. Queue logic uses shared globals and IRQ masking with comments describing race-prone behavior; maintenance risk is high. Falcon and TT diverge in supported formats, stereo rules, and mixer semantics, increasing conditional complexity.

Study notes: the file is easiest to understand in layers: conversion routines, low-level hardware control, queue/IRQ scheduler, then mixer/ioctl glue. The comments around `AtaPlay()` and `AtaInterrupt()` are important because `write_sq.active` is overloaded with hardware scheduling state, not just a boolean.
