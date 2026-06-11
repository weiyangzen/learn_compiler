# Research: sources/bpf-next/sound/pci/cs46xx/cs46xx_lib.c

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/cs46xx_lib.c`
- Purpose: main CS46xx ALSA driver implementation covering AC97 access, firmware loading, DSP start/reset, PCM playback/capture, interrupt handling, mixer controls, raw MIDI, gameport, suspend/resume, and board-specific quirks.
- Important symbols/configuration: the file splits heavily on `CONFIG_SND_CS46XX_NEW_DSP`; the new-DSP path loads named modules (`cwc4630`, `cwcasync`, `cwcsnoop`, `cwcbinhack`, `cwcdma`) and delegates graph construction to SPOS helpers, while the old path downloads a monolithic `ba1` image.
- Core dependencies: ALSA PCM/control/rawmidi/proc APIs, PCI/firmware/PM/io helpers, `cs46xx_lib.h` register accessors, and the DSP/SPOS interface in `dsp_spos.h`; many register operations are direct BA0/BA1 pokes with hard-coded protocol sequences.
- Integration role: this is the host-facing orchestration layer. PCM open/prepare/trigger paths either program legacy DMA registers or manipulate DSP SCBs; mixer/SPDIF controls translate ALSA controls into DSP graph changes; interrupt handling routes voice/capture IRQs into `snd_pcm_period_elapsed()`.
- Risks: heavy reliance on magic register values, polling loops, and undocumented hardware behavior; multiple comments document known SPDIF desynchronization and board-specific amplifier quirks; SCB field accesses use raw offsets like `SCBVolumeCtrl`, so layout drift would break runtime behavior.
- Study notes: trace these flows first: `snd_cs46xx_create()` -> `snd_cs46xx_chip_init()` -> `snd_cs46xx_start_dsp()`; then PCM via `*_hw_params()`/`*_prepare()`/`*_trigger()`; then resume via `snd_cs46xx_resume()` and `cs46xx_dsp_resume()` to understand what state is reconstructed versus reloaded.
