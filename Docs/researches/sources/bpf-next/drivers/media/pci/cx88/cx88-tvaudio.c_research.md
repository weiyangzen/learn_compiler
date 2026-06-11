# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-tvaudio.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-tvaudio.c`
Purpose: programs the cx88 audio DSP/register block for analog TV/radio standards, stereo mode selection, NICAM detection, and background auto-switching.

Important symbols/configuration: module params `audio_debug`, `always_analog`, `radio_deemphasis`; register-sequence helper `set_audio_registers()`; start/finish wrappers `set_audio_start()/set_audio_finish()`; standard setup functions `set_audio_standard_BTSC/NICAM/A2/EIAJ/FM`; runtime controls `cx88_set_tvaudio()`, `cx88_get_stereo()`, `cx88_set_stereo()`, `cx88_audio_thread()`; `cx88_detect_nicam()`.

Dependencies: cx88 register API, V4L2 tuner enums, audio DMA helpers `cx88_start_audio_dma()/cx88_stop_audio_dma()`, board flags such as `CX88_MPEG_BLACKBIRD`.

Integration role: translates `core->tvaudio`, `core->use_nicam`, and tuner/radio mode changes from `cx88-video.c` into low-level audio DSP programming. Maintains user-visible audio mode state and feeds stereo status back to tuner ioctls.

Risks: large opaque register tables with comments like “voodoo”; EIAJ support is stubbed/unknown; standard detection for A2 is incomplete; many paths rely on timing delays and repeated reprogramming of the DSP and DMA.

Study notes: the sequence is usually mute -> program mode/registers -> restart DMA -> unmute. `core->use_nicam` gates many later decisions.
