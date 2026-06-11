# Research: sources/bpf-next/sound/pci/trident/trident_main.c

Source group: `group-004259-f23aa0e4316e`
Grouped report: `Docs/researches/groups/group-004259-f23aa0e4316e_research.md`

## `sources/bpf-next/sound/pci/trident/trident_main.c`
- Purpose: main Trident runtime implementation: AC97 I/O, hardware init/reset for DX/NX/SiS7018, PCM/foldback/SPDIF setup, voice programming, interrupt handling, mixer controls, proc reporting, gameport support, and PM hooks.
- Important symbols/configuration: core helpers include `snd_trident_write_voice_regs()`, `snd_trident_convert_rate()`, `snd_trident_trigger()`, and `snd_trident_interrupt()`. Playback/capture/SPDIF/foldback each have distinct `snd_pcm_ops`. Mixer state is split between global controls (`musicvol_wavevol`, SPDIF/AC97 toggles) and per-substream PCM mixer entries (`pcm_mixer[]`).
- Dependencies: ALSA PCM/control/AC97 APIs, gameport, rawmidi, procfs helpers, PCI/MMIO/PIO, and `trident_memory.c` for NX TLB-backed buffers. It exports several symbols used by other translation units.
- Integration role: this is the real engine behind the probe wrapper. `snd_trident_create()` initializes the chip, mixer, proc entry, voices, and NX TLB if needed. PCM open allocates voices; prepare populates hardware registers; trigger starts/stops real and surrogate IRQ voices; interrupt code filters spurious IRQs and advances ALSA periods.
- Risks: synchronization logic is highly nontrivial. Extra voices are used as interrupt generators when period geometry does not match hardware behavior, similar to SiS7019. The ISR unlocks around `snd_pcm_period_elapsed()`, then relocks, which is necessary but subtle. A visible risk in this snippet is `snd_trident_spdif_open()` assigning `runtime->hw` backwards: SiS7018 appears to receive the variable-rate profile and non-SiS the fixed-48k profile, which contradicts surrounding prepare logic.
- Study notes: follow one path end-to-end: `open -> hw_params -> prepare -> trigger -> interrupt -> pointer -> hw_free`. Then compare ordinary playback with SiS7018 capture and NX SPDIF, because those are the most specialized branches. The `isync`, `isync2`, and `isync3` flags are essential to understanding surrogate-interrupt resynchronization.
