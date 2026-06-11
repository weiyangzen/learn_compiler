# Research: sources/bpf-next/sound/pci/trident/trident.h

Source group: `group-004259-f23aa0e4316e`
Grouped report: `Docs/researches/groups/group-004259-f23aa0e4316e_research.md`

## `sources/bpf-next/sound/pci/trident/trident.h`
- Purpose: shared ABI/header for the Trident driver family: device IDs, register offsets, bitfields, core structs, and exported function prototypes.
- Important symbols/configuration: hardware register maps for global control, channel registers, AC97 variants (DX/NX/SiS), SPDIF, joystick, and NX TLB support; `struct snd_trident`, `struct snd_trident_voice`, `struct snd_trident_tlb`, and `struct snd_trident_pcm_mixer` define the driver’s persistent model. `ChanMap`, `pcm_mixer[32]`, and the 64-entry `synth.voices` array explain channel allocation policy.
- Dependencies: ALSA PCM/MPU401/AC97/util_mem infrastructure and PCI ID macros.
- Integration role: central contract between `trident.c`, `trident_main.c`, and `trident_memory.c`. The memory allocator relies on `snd_trident_tlb`; runtime code relies on per-voice fields like `extra`, `isync*`, `memblk`, and mixer parameters.
- Risks: many fields are dual-use across playback, capture, SPDIF, and synth paths. Misunderstanding whether a field is DX/NX/SiS-specific can lead to incorrect register packing.
- Study notes: separate “hardware register definitions” from “software model structs”. The per-voice fields (`CSO`, `ESO`, `Delta`, `Attribute`, `isync*`) are the vocabulary needed to follow `trident_main.c`.
