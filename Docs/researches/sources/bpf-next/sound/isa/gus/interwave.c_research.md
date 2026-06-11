# Research: sources/bpf-next/sound/isa/gus/interwave.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/interwave.c`
- Main frontend for AMD InterWave boards, with optional STB-specific TEA6330T support behind `SNDRV_STB`.
- Handles ISA and PnP probing, InterWave detection via writable version register behavior, memory/ROM bank discovery, board register restore, shared IRQ dispatch between GF1 and WSS codec, mixer customization, rawmidi enablement, and PM restore logic.
- Important pieces: `snd_interwave_detect_memory()` derives RAM bank sizes and ROM presence; `snd_interwave_probe()` wires shared IRQ, WSS codec, optional GF1 PCM, custom mixer names, and rawmidi; STB builds additionally expose a bit-banged I2C bus for `tea6330t`.
- Depends on the GUS core, ALSA WSS, optional PnP, and optional I2C/TEA6330T. `snd_interwave_init()` marks the card as codec/max/interwave capable and restores required compatibility/decode registers.
- Risks/study notes: memory layout restore on resume is nontrivial and reconstructs the InterWave memory config from detected bank sizes. The file mixes legacy ISA probing with PnP card flows and board-family-specific branding heuristics.
