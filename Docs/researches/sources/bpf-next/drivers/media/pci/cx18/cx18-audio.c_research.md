# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-audio.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-audio.c`
- Purpose: cx18 board-level audio routing helper.
- Important symbols: `cx18_audio_set_io()` chooses audio input based on radio/user state, routes external mux subdevices, calls hardware audio-control subdevice, and programs internal `CX18_AUDIO_ENABLE` mux bits.
- Dependencies: board description (`cx18_card_audio_input`), V4L2 subdev routing, direct register IO helpers.
- Integration role: aligns board-specific mux chips and cx18 internal mux so audio capture path matches selected source.
- Risks: direct magic-register programming bypasses subdev abstraction for the internal mux; forced toggle when requested setting already matches suggests hardware latching quirks.
- Study notes: this is the high-level “select current audio source” entry point for cx18 cards.
