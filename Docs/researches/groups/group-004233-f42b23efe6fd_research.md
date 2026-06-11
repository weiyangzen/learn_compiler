## `sources/bpf-next/sound/oss/dmasound/dmasound_core.c`
Purpose: machine-independent OSS DMA sound core for m68k-era backends. It owns `/dev/dsp`, `/dev/audio`, `/dev/mixer`, `/dev/sndstat`, buffer lifecycle, ioctl handling, shared playback settings, and module/global exports used by low-level drivers.

Important symbols/configuration: `struct sound_settings dmasound`, exported `dmasound_init()/dmasound_deinit()`, `dmasound_write_sq`, module params `dmasound_catchRadius`, `numWriteBufs`, `writeBufSize`, and core revisions `DMASOUND_CORE_REVISION/EDITION`. `sound_set_*()` updates soft settings; `sound_copy_translate()` dispatches through `TRANS` conversion hooks. Queue state lives in `write_sq`/`struct sound_queue`, with fragment control via `sq_setup()` and `set_queue_frags()`.

Dependencies/integration: depends heavily on `dmasound.h` abstractions, especially `dmasound.mach.*` callbacks for DMA alloc/free, IRQ init/cleanup, playback start, format/volume programming, mixer hooks, and per-machine queue setup. The low-level backends provide translations and hardware defaults; this file exposes the common OSS-facing behavior.

Risks: comments already acknowledge racey shared-resource ownership and queue locking. `sq_open2()` and shared-owner logic are minimally synchronized. `state_open()` uses repeated `sprintf()` into a fixed 768-byte buffer and only detects overflow after writing. `sq_poll()` returns a negative setup error through a `__poll_t`-typed function. Boot-parameter parsing references `catchRadius` while the visible module param/export name is `dmasound_catchRadius`, so correctness depends on unseen aliases/macros.

Study notes: the file is best read as three layers: OSS file ops, queue engine, then registration/setup. The core assumes one active write queue and defers almost all hardware semantics to `dmasound.mach`, so backend behavior is defined by how Paula/Q40/etc. fill that interface.

## `sources/bpf-next/sound/oss/dmasound/dmasound_paula.c`
Purpose: Amiga Paula backend for the OSS DMA sound core. It adapts core queueing and translation logic to Paula’s audio DMA channels and Amiga-specific chip memory/interrupts.

Important symbols/configuration: `machAmiga` populates the `MACHINE` vtable, `transAmiga` supplies format translators, and defaults come from `def_hard`/`def_soft`. `AmiInit()` derives Paula period from `dmasound.soft.speed`, `AmiSetFormat()` switches 8-bit vs pseudo-14-bit paths, `AmiPlay()/AmiInterrupt()` implement frame scheduling, and `AmiMixerIoctl()` exposes only volume/treble mixer controls. `write_sq_block_size_half/_quarter` are precomputed layout helpers for stereo/14-bit packing.

Dependencies/integration: depends on Amiga platform APIs (`amiga_chip_alloc`, `amiga_custom`, `IRQ_AMIGA_AUD0`, `ZTWO_PADDR`, CIA/heartbeat hooks) plus the exported mu-law/A-law tables from `dmasound_core.c`. It plugs into the core by setting `dmasound.mach` in `amiga_audio_probe()` and then calling `dmasound_init()`.

Risks: translation code does a lot of per-byte/per-sample `get_user()` work, so CPU cost is high. Pseudo-14-bit output only works at full volume; otherwise the driver silently falls back to 8-bit playback. Heartbeat and low-pass filter share hardware lines, so sound side effects depend on platform heartbeat configuration. State reporting uses bounded `space` only after writing, not before each append.

Study notes: this backend’s main complexity is memory layout, not format negotiation. The translator functions physically split samples across Paula channels, so understanding `AmiPlayNextFrame()` is key to understanding why the buffer packing helpers exist.

## `sources/bpf-next/sound/oss/dmasound/dmasound_q40.c`
Purpose: Q40/Q60 backend for the OSS DMA sound core. It supports simple 8-bit playback and software rate adaptation for hardware that only runs at 10 kHz or 20 kHz.

Important symbols/configuration: `machQ40`, defaults `def_hard`/`def_soft`, and three translator tables `transQ40Normal`, `transQ40Expanding`, `transQ40Compressing`. `Q40Init()` picks exact-rate, expansion, or compression mode based on `catchRadius` and requested speed. `expand_bal`/`expand_data` hold state across writes for sample-rate conversion. IRQ flow is split across `Q40StereoInterrupt()`, `Q40MonoInterrupt()`, and `Q40Interrupt()`.

Dependencies/integration: depends on Q40 register macros and interrupt APIs from `asm/q40ints.h` / `asm/q40_master.h`, plus the 8-bit law conversion tables exported by the core. It installs itself by setting `dmasound.mach = machQ40` when `MACH_IS_Q40` and then calling `dmasound_init()`.

Risks: only 8-bit formats are supported; 16-bit hooks are `NULL`. `Q40PlayNextFrame()` tears down and re-requests the sample IRQ on each frame depending on mono/stereo state, which is unusual and potentially fragile. `Q40SetVolume()` is stubbed and returns `0`, so mixer semantics are effectively absent. Like the core, this file visibly relies on a `catchRadius` symbol that is not declared in the visible subset.

Study notes: unlike Paula, the interesting part here is the software resampler. The `ctx` and `ctc` variants are not generic SRC; they are simple stateful duplicate/drop algorithms driven by `expand_bal`.

## `sources/bpf-next/sound/parisc/Kconfig`
Purpose: Kconfig entry point for PA-RISC ALSA sound support.

Important symbols/configuration: `menuconfig SND_GSC` gates GSC sound devices and defaults to `y` when `GSC` is enabled. `config SND_HARMONY` is a tristate for the Harmony/Vivace chip and selects `SND_PCM`.

Dependencies/integration: this file is the configuration front door for the Harmony driver in the same directory. Build enablement is controlled by platform dependency `GSC`.

Risks: minimal; only one concrete driver is exposed in this subset, so PA-RISC sound coverage here is narrow.

Study notes: this Kconfig is intentionally small because most behavior lives in the ALSA driver, not in configuration-time feature composition.

## `sources/bpf-next/sound/parisc/Makefile`
Purpose: build glue for PA-RISC ALSA sound objects.

Important symbols/configuration: `snd-harmony-y := harmony.o` defines the module object list. `obj-$(CONFIG_SND_HARMONY) += snd-harmony.o` wires the config symbol to the final module/built-in object.

Dependencies/integration: directly matches `Kconfig`’s `SND_HARMONY`. No extra helper objects are present in this subset.

Risks: none beyond normal Kbuild wiring.

Study notes: the driver is single-translation-unit from Kbuild’s perspective; all structure sharing is via `harmony.h`.

## `sources/bpf-next/sound/parisc/harmony.c`
Purpose: ALSA driver for HP Harmony audio on PA-RISC/LASI systems. It implements PCM playback/capture, interrupt-driven buffer advancement, mixer controls, and probe/remove logic.

Important symbols/configuration: rate table `snd_harmony_rates` plus `rate_bits`; two `snd_pcm_hardware` capability structs with fixed `BUF_SIZE` periods and up to `MAX_BUFS`; trigger/prepare/open/close/pointer ops for playback and capture; `snd_harmony_interrupt()` handling `HARMONY_DSTATUS_PN/RN`; mixer control builders using `HARMONY_VOLUME` and custom input-route control. `snd_harmony_create()` maps registers and requests IRQ; `snd_harmony_pcm_init()` allocates graveyard/silence DMA and managed PCM buffers.

Dependencies/integration: depends on ALSA core/PCM/control APIs, PARISC device model, DMA pages, and register definitions in `harmony.h`. The driver is half-duplex at runtime: playback trigger refuses if capturing, and capture trigger refuses if playing.

Risks: the driver mixes lock helpers (`guard`, `scoped_guard`) with helper functions that also take locks, so lock ordering matters. Pointer callbacks use raw current-address subtraction and return `0` on out-of-range instead of normal wrap handling. The hardware periods are fixed to `PAGE_SIZE`, which simplifies DMA but narrows ALSA negotiation. Silence/graveyard buffers persist for driver lifetime, so failures after one allocation can leak until driver teardown.

Study notes: start with the interrupt path and the `st` state machine. The driver’s design is “hardware-next-buffer registers + period elapsed callback”, with graveyard/silence DMA used as safe fallbacks when no real stream is active.

## `sources/bpf-next/sound/parisc/harmony.h`
Purpose: local hardware/driver definitions shared by `harmony.c`.

Important symbols/configuration: `struct snd_harmony` stores register base, DMA state, PCM substreams, mixer/stream status, stats, and two spinlocks. `struct harmony_buffer` tracks DMA ring position. Constants define MMIO offsets, register bitfields, gain-field layouts, supported sample-rate encodings, and buffer sizing (`BUF_SIZE = PAGE_SIZE`, `MAX_BUFS = 16`).

Dependencies/integration: consumed directly by the Harmony driver. The rate constants line up with `snd_harmony_rates`/`rate_bits` in `harmony.c`, and gain-field constants drive the mixer control packing/unpacking logic.

Risks: buffer geometry is rigid and encoded in macros, so any ABI/behavior change requires coordinated edits in both hardware structs and PCM capability tables.

Study notes: this header is effectively the Harmony register manual distilled into C macros. Understanding the `HARMONY_GAIN_*` bit layout makes the mixer code much easier to read.

## `sources/bpf-next/sound/pci/Kconfig`
Purpose: top-level Kconfig for ALSA PCI drivers.

Important symbols/configuration: `menuconfig SND_PCI` gates PCI sound support and defaults to `y` when `PCI` is enabled. This subset visibly includes `SND_AD1889` plus many other PCI drivers, each with their `select` and platform dependency lines. `SND_AD1889` is notable here because it selects `SND_AC97_CODEC`, tying into the AC97 support files in this work item.

Dependencies/integration: acts as the configuration matrix for `sound/pci/Makefile` and for subdirectories such as `ac97/`. The `select SND_AC97_CODEC` edges are the visible integration path into `ac97_codec.c`.

Risks: heavy use of `select` means enabling a PCI driver can pull in codec/core pieces implicitly; dependency mistakes here affect build coverage more than runtime behavior.

Study notes: for this subset, read it mainly as the feature graph feeding the PCI Makefile and AC97 codec library.

## `sources/bpf-next/sound/pci/Makefile`
Purpose: Kbuild manifest for ALSA PCI drivers and shared PCI subdirectories.

Important symbols/configuration: per-driver object lists like `snd-ad1889-y := ad1889.o`, `obj-$(CONFIG_SND_AD1889) += snd-ad1889.o`, plus the aggregate `obj-$(CONFIG_SND) += ... ac97/ ...` list for driver subdirectories and shared code.

Dependencies/integration: this is the build bridge between `sound/pci/Kconfig` symbols and concrete objects. The `ac97/` subdir is built whenever sound is enabled, not only when a specific driver is selected.

Risks: because `ac97/` is under `obj-$(CONFIG_SND)`, buildability of the shared codec code matters broadly across PCI sound, not just AC97-specific drivers.

Study notes: useful for understanding link boundaries: some legacy drivers are single objects, while larger families live in subdirectories.

## `sources/bpf-next/sound/pci/ac97/Makefile`
Purpose: Kbuild rules for the shared AC97 codec support library.

Important symbols/configuration: `snd-ac97-codec-y := ac97_codec.o ac97_pcm.o`, with optional `ac97_proc.o` when `CONFIG_SND_PROC_FS` is enabled. `obj-$(CONFIG_SND_AC97_CODEC) += snd-ac97-codec.o` makes this a reusable shared module/object.

Dependencies/integration: selected by many PCI drivers via `SND_AC97_CODEC`. The library is split into codec core, PCM helpers, and optional procfs support.

Risks: because this is shared infrastructure, build or symbol issues propagate to many drivers.

Study notes: the Makefile shows the intended layering: `ac97_codec.c` is mixer/control/codec-management heavy, while PCM and procfs are separated.

## `sources/bpf-next/sound/pci/ac97/ac97_codec.c`
Purpose: central ALSA AC97 codec framework. It handles codec/bus creation, register read/write/cache helpers, vendor/codec identification, mixer/control construction, S/PDIF handling, power management, resume/suspend, and board-specific quirks.

Important symbols/configuration: vendor and codec ID tables (`snd_ac97_codec_id_vendors`, `snd_ac97_codec_ids`), low-level I/O helpers `snd_ac97_write/read/update/update_bits`, bus constructor `snd_ac97_bus()`, codec constructor `snd_ac97_mixer()`, mixer builders `snd_ac97_mixer_build()` and `snd_ac97_modem_build()`, power helpers `snd_ac97_powerdown()` / `update_power_regs()`, and quirk application via `snd_ac97_tune_hardware()`. Module params include `enable_loopback` and optional `power_save`.

Dependencies/integration: depends on ALSA core/control/PCM APIs, `sound/ac97_codec.h`, `ac97_id.h`, and `ac97_patch.c` for vendor-specific patch callbacks. PCI drivers use this file as shared infrastructure to instantiate codec devices on an `snd_ac97_bus`. It also registers per-codec `struct device` objects on `ac97_bus_type`.

Risks: this file is extremely stateful. Register validity is codec-specific, paging is mutex-protected but easy to misuse, and resume/power logic assumes cached register state is accurate. `snd_ac97_read_cache()` visibly does not set `reg_accessed` after a read because the `set_bit()` is commented out, which affects later restore logic and may be intentional but is easy to misread. Mixer auto-probing writes test patterns into hardware registers to discover capabilities, so broken codecs can misbehave under probing. Quirk handlers can rename/remove/rebind mixer controls after generic creation, making control topology data-dependent.

Study notes: read in four passes: register/cache primitives, mixer-control templates, codec bring-up in `snd_ac97_mixer()`, then power/quirk handling. The code is framework-style rather than per-device logic, so many “odd” branches are codec workarounds rather than normal flow.

## `sources/bpf-next/sound/pci/ac97/ac97_id.h`
Purpose: shared AC97 codec ID constants used for matching and codec-specific behavior.

Important symbols/configuration: named `AC97_ID_*` macros for many common codecs plus masks like `AC97_ID_CS_MASK`. These values are referenced by the codec-ID tables and by register-validity / quirk checks in `ac97_codec.c`.

Dependencies/integration: included by `ac97_codec.c`; it is the canonical list of magic IDs for visible matching logic.

Risks: static ID tables must stay synchronized with the broader codec database and patch logic; stale or incomplete IDs degrade feature detection.

Study notes: this file is lookup data, not behavior. Useful mainly when tracing why a specific codec gets a given patch or validity rule.

## `sources/bpf-next/sound/pci/ac97/ac97_local.h`
Purpose: private declarations for the AC97 implementation.

Important symbols/configuration: prototypes for `snd_ac97_get_name()` and `snd_ac97_update_bits_nolock()`, plus procfs init/done declarations with `CONFIG_SND_PROC_FS` stubs when procfs support is disabled.

Dependencies/integration: consumed by the AC97 implementation pieces to avoid exposing these helpers publicly beyond the local directory/build unit.

Risks: none significant; the procfs stub macros help keep callers simple but hide feature absence at compile time.

Study notes: this header marks the internal API boundary of the AC97 library. It is small because most shared definitions live in public ALSA headers.
