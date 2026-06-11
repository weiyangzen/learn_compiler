# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp_audio.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dp_audio.c`
- Purpose: optional ALSA SoC audio frontend for DP audio, creating CPU DAI, DMAengine PCMs, a sound card, and programming DP/audio mixer registers during stream startup/shutdown.
- Important symbols: `struct zynqmp_dpsub_audio` stores MMIO base, card/link definitions, stream-enable state, sample rate, and cached volumes; `dp_dai_hw_params()` sets audio clock, mixer volumes, IEC958 channel status, DP audio channels, and enables runtime PM + audio; `dp_dai_hw_free()` tears audio down when the last stream stops.
- Dependencies: ALSA core/SoC/DMAengine PCM APIs, subsystem clock/runtime PM/DP helpers, audio register definitions.
- Integration role: adds monitor playback capability on top of the display subsystem when audio clocks and DMA channels exist.
- Risks: only 44.1 kHz and 48 kHz stereo `S16_LE` are accepted; reset is commented out as non-working; stream-rate changes are blocked while any stream is active; there is an explicit drvdata “hack” around `devm_snd_soc_register_card()`.
- Study notes: volume controls are virtualized through component `.read/.write` callbacks because both channels share one hardware register and the hardware may be disabled when userspace updates controls.
