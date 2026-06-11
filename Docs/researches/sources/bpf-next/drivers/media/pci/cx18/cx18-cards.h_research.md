# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-cards.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-cards.h`
- Purpose: shared board-description schema and capability/input flag definitions.
- Important symbols: `CX18_HW_*` bit flags classify subordinate hardware; `CX18_CARD_INPUT_*` constants define logical input types; `CX18_CAP_ENCODER` bundles the V4L2 capability set exported by analog encoder cards.
- Data model: `struct cx18_card` aggregates per-board routing, GPIO policy, tuner probing addresses, DDR parameters, and optional PCI match tables; smaller structs describe video/audio inputs, GPIO reset/audio routing, tuner compatibility, and DDR setup.
- Dependencies/integration: used by probe, GPIO, I2C, audio/video routing, and card-query paths; effectively the static board ABI inside the driver.
- Risks/study notes: `name` and `comment` are non-const `char *` even though all current users pass string literals; array sizes (`MAX_VIDEO_INPUTS`, `MAX_AUDIO_INPUTS`, `MAX_TUNERS`) constrain all board definitions.
