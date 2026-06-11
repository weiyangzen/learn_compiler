## `sources/bpf-next/sound/pci/sis7019.c`
- Purpose: ALSA PCI driver for the SiS7019 audio accelerator. It owns PCI probe/remove lifecycle, AC97 codec access, PCM playback/capture setup, IRQ handling, suspend/resume state save/restore, and voice allocation.
- Important symbols/configuration: `struct voice` models one hardware playback/capture/timing channel, with flags for allocation and timing strategy (`VOICE_SSO_TIMING`, `VOICE_SYNC_TIMING`). `struct sis7019` is the per-card state: MMIO/PIO bases, IRQ, AC97 instances, 64 playback voices plus one capture voice, silence/suspend pages, and locking (`ac97_mutex`, `voice_lock`). Module params `index`, `id`, `enable`, `codecs` influence card creation and expected codec presence.
- Dependencies: ALSA core/PCM/AC97 APIs, PCI DMA mapping, Linux IRQ/PM helpers, and register definitions from `sis7019.h`. It uses AC97 mixer creation via `snd_ac97_bus()`/`snd_ac97_mixer()` and managed PCM buffers via `snd_pcm_set_managed_buffer_all()`.
- Integration role: `__snd_sis7019_probe()` creates the card, initializes hardware with `sis_chip_create()`/`sis_chip_init()`, creates mixer and PCM devices, then registers the card. Playback/capture ops share `sis_pcm_trigger()` and `sis_pcm_pointer()`. For capture with more than two periods, the driver borrows a playback voice as a silent timing channel.
- Risks: timing logic is subtle and hardware-specific; `sis_update_voice()` mixes virtual-period bookkeeping, capture/playback synchronization, and SSO updates, so off-by-one or wraparound bugs would show as period jitter. AC97 I/O is timeout-driven and may fail on slow or broken hardware. Suspend/resume restores raw MMIO state pages, which is efficient but tightly coupled to device layout.
- Study notes: start with the three timing modes in the file header, then trace `sis_alloc_timing_voice()` -> `sis_prepare_timing_voice()` -> `sis_update_voice()` -> `sis_interrupt()`. The capture path is easiest to understand if treated as “real DMA channel plus optional silent playback metronome”.

## `sources/bpf-next/sound/pci/sis7019.h`
- Purpose: register map and bitfield definitions for SiS7019 direct registers, parameter RAM regions, DMA channel descriptors, mixer routing tables, and wave-engine control blocks.
- Important symbols/configuration: top-level control/IRQ/AC97 registers (`SIS_GCR`, `SIS_GIER`, `SIS_GISR`, `SIS_AC97_*`), playback/capture DMA register layouts (`SIS_PLAY_DMA_*`, `SIS_CAPTURE_DMA_*`), mixer parameter RAM helpers (`SIS_MIXER_START_ADDR`, `SIS_MIXER_ADDR`), and wave engine addressing (`SIS_WAVE_ADDR`, `SIS_WAVE_*`).
- Dependencies: consumed heavily by `sis7019.c`; the macros encode the driver’s ABI with hardware. Address macros assume the MMIO layout and channel-count conventions used in the C file.
- Integration role: this header is effectively the hardware contract. The driver composes register values directly from these constants rather than via helper structs, so correctness of masks/shifts is critical.
- Risks: typos or semantic mistakes here would silently corrupt low-level programming. Some names expose hardware quirks directly, so callers must understand whether fields are sample counts, byte counts, upper/lower halves, or channel selectors.
- Study notes: map the header in layers: global control/IRQ, AC97 link, per-channel playback/capture DMA, mixer RAM, then wave RAM. The address macros explain why `sis7019.c` stores `ctrl_base` and `wave_base` inside each `voice`.

## `sources/bpf-next/sound/pci/sonicvibes.c`
- Purpose: ALSA PCI driver for the S3 SonicVibes card, covering PCM playback/capture, mixer controls, MPU-401 MIDI, OPL3 synth hookup, optional gameport, DDMA programming, and device initialization.
- Important symbols/configuration: `struct sonicvibes` stores I/O ports, DDMA regions, current format/enable bits, active substreams, mixer state handles, and lock state. Register definitions are local to this file: enhanced direct registers (`SV_REG_*`), indirect codec/mixer registers (`SV_IREG_*`), DDMA registers, and record-source encodings.
- Dependencies: ALSA PCM/control/rawmidi/OPL3/gameport APIs, PCI config space reads/writes, direct port I/O, and DMA masking. Rate handling uses custom PLL programming (`snd_sonicvibes_pll()`, `snd_sonicvibes_setpll()`) plus ALSA hw constraints.
- Integration role: `snd_sonicvibes_create()` enables the device, acquires IRQ and DDMA resources, initializes chip registers, and sets mixer defaults; `__snd_sonic_probe()` layers PCM, mixer, MIDI UART, OPL3, and gameport on top before card registration.
- Risks: the file itself documents unstable hardware behavior. Pointer reporting depends on reading DDMA countdown registers and subtracting from cached buffer sizes. Interrupt handling mixes PCM, MIDI, and hardware up/down-button events. A visible code risk is that `snd_sonicvibes_interrupt()` notifies `master_mute`/`master_volume`, but this snippet never assigns those pointers, so correctness depends on code not shown or a latent bug.
- Study notes: understand three planes separately: DDMA engines (`setdmaa`/`setdmac`), indexed mixer/register access (`snd_sonicvibes_in/out*`), and ALSA control macros (`SONICVIBES_SINGLE/DOUBLE/MUX`). The rate path is worth focused study because playback and capture use different clocking mechanisms.

## `sources/bpf-next/sound/pci/trident/Makefile`
- Purpose: build definition for the ALSA Trident driver module.
- Important symbols/configuration: `snd-trident-y := trident.o trident_main.o trident_memory.o` composes the module from probe glue, main device logic, and TLB memory management. `obj-$(CONFIG_SND_TRIDENT) += snd-trident.o` ties build inclusion to Kconfig.
- Dependencies: kernel kbuild and the `CONFIG_SND_TRIDENT` option.
- Integration role: reveals module partitioning. `trident.c` is the PCI entrypoint, `trident_main.c` implements most runtime behavior, and `trident_memory.c` is only needed for NX virtual-addressed playback memory.
- Risks: minimal by itself; the main study value is the code split.
- Study notes: use this file to orient navigation before reading the larger Trident sources.

## `sources/bpf-next/sound/pci/trident/trident.c`
- Purpose: PCI probe/registration front-end for Trident 4DWave DX/NX and SiS 7018 cards.
- Important symbols/configuration: module params `pcm_channels` and `wavetable_size` feed directly into `snd_trident_create()`. `snd_trident_ids[]` matches DX, NX, and SiS7018 PCI IDs. `snd_trident_probe()` decides device naming, PCM device numbering, optional foldback/SPDIF devices, MIDI creation, and gameport setup.
- Dependencies: ALSA card allocation/registration, the exported Trident core functions declared in `trident.h`, PCI IDs from kernel headers, and PM ops `snd_trident_pm`.
- Integration role: thin orchestration layer. It does not touch hardware directly beyond passing the PCI device to `snd_trident_create()`. Feature exposure is device-variant dependent: foldback on DX/NX, SPDIF on NX/SI7018, MIDI only on non-SiS.
- Risks: feature matrix is encoded procedurally, so small condition mistakes change user-visible devices. The `pcm_spdif_device` argument to `snd_trident_create()` is derived from probe-time device enumeration and later reused by mixer/SPDIF control setup.
- Study notes: read this first for the high-level topology, then jump into `trident_main.c` for actual mechanics. The `((vendor << 16) | device)` pattern is the key discriminator used throughout the Trident codebase.

## `sources/bpf-next/sound/pci/trident/trident.h`
- Purpose: shared ABI/header for the Trident driver family: device IDs, register offsets, bitfields, core structs, and exported function prototypes.
- Important symbols/configuration: hardware register maps for global control, channel registers, AC97 variants (DX/NX/SiS), SPDIF, joystick, and NX TLB support; `struct snd_trident`, `struct snd_trident_voice`, `struct snd_trident_tlb`, and `struct snd_trident_pcm_mixer` define the driver’s persistent model. `ChanMap`, `pcm_mixer[32]`, and the 64-entry `synth.voices` array explain channel allocation policy.
- Dependencies: ALSA PCM/MPU401/AC97/util_mem infrastructure and PCI ID macros.
- Integration role: central contract between `trident.c`, `trident_main.c`, and `trident_memory.c`. The memory allocator relies on `snd_trident_tlb`; runtime code relies on per-voice fields like `extra`, `isync*`, `memblk`, and mixer parameters.
- Risks: many fields are dual-use across playback, capture, SPDIF, and synth paths. Misunderstanding whether a field is DX/NX/SiS-specific can lead to incorrect register packing.
- Study notes: separate “hardware register definitions” from “software model structs”. The per-voice fields (`CSO`, `ESO`, `Delta`, `Attribute`, `isync*`) are the vocabulary needed to follow `trident_main.c`.

## `sources/bpf-next/sound/pci/trident/trident_main.c`
- Purpose: main Trident runtime implementation: AC97 I/O, hardware init/reset for DX/NX/SiS7018, PCM/foldback/SPDIF setup, voice programming, interrupt handling, mixer controls, proc reporting, gameport support, and PM hooks.
- Important symbols/configuration: core helpers include `snd_trident_write_voice_regs()`, `snd_trident_convert_rate()`, `snd_trident_trigger()`, and `snd_trident_interrupt()`. Playback/capture/SPDIF/foldback each have distinct `snd_pcm_ops`. Mixer state is split between global controls (`musicvol_wavevol`, SPDIF/AC97 toggles) and per-substream PCM mixer entries (`pcm_mixer[]`).
- Dependencies: ALSA PCM/control/AC97 APIs, gameport, rawmidi, procfs helpers, PCI/MMIO/PIO, and `trident_memory.c` for NX TLB-backed buffers. It exports several symbols used by other translation units.
- Integration role: this is the real engine behind the probe wrapper. `snd_trident_create()` initializes the chip, mixer, proc entry, voices, and NX TLB if needed. PCM open allocates voices; prepare populates hardware registers; trigger starts/stops real and surrogate IRQ voices; interrupt code filters spurious IRQs and advances ALSA periods.
- Risks: synchronization logic is highly nontrivial. Extra voices are used as interrupt generators when period geometry does not match hardware behavior, similar to SiS7019. The ISR unlocks around `snd_pcm_period_elapsed()`, then relocks, which is necessary but subtle. A visible risk in this snippet is `snd_trident_spdif_open()` assigning `runtime->hw` backwards: SiS7018 appears to receive the variable-rate profile and non-SiS the fixed-48k profile, which contradicts surrounding prepare logic.
- Study notes: follow one path end-to-end: `open -> hw_params -> prepare -> trigger -> interrupt -> pointer -> hw_free`. Then compare ordinary playback with SiS7018 capture and NX SPDIF, because those are the most specialized branches. The `isync`, `isync2`, and `isync3` flags are essential to understanding surrogate-interrupt resynchronization.

## `sources/bpf-next/sound/pci/trident/trident_memory.c`
- Purpose: page-table/TLB allocator for Trident NX virtual-addressed DMA buffers. It maps ALSA DMA buffers into the chip’s 4096-entry hardware TLB and replaces freed mappings with a silent page.
- Important symbols/configuration: compile-time handling for `PAGE_SIZE == 4096`, `8192`, or arbitrary multiples determines how OS pages correspond to Trident pages. `search_empty()` allocates aligned ranges in `snd_util_memhdr`; `snd_trident_alloc_sg_pages()` and `snd_trident_alloc_cont_pages()` populate TLB entries from scatter-gather or contiguous ALSA buffers.
- Dependencies: `struct snd_trident_tlb` from `trident.h`, ALSA util-mem allocator internals, PCM runtime DMA metadata, and endian helpers for TLB entry format.
- Integration role: only relevant when `trident->tlb.entries` is enabled, i.e. NX virtual-address mode. `trident_main.c` calls `snd_trident_alloc_pages()` during `hw_params` and `snd_trident_free_pages()` during `hw_free`.
- Risks: correctness depends on page alignment, 30-bit/1GB address assumptions, and exact coupling between ALSA DMA buffer layout and TLB population. Failure paths must both free the util-mem block and leave TLB state sane.
- Study notes: first understand the abstract model: Trident hardware wants 4KB pages regardless of host `PAGE_SIZE`. Then read the macro layer that normalizes this, because the rest of the file assumes those helpers hide page-size differences cleanly.
