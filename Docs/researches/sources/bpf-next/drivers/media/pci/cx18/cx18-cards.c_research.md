# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-cards.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-cards.c`
- Purpose: board database for CX18 cards plus small helpers that expose card-defined video/audio inputs to V4L2.
- Important content: static `struct cx18_card` entries encode per-board capabilities, mux hardware, physical input routing (`CX18_AV_*`), tuner choices, DDR timings, GPIO reset/audio-mux behavior, and optional PCI-ID match tables.
- Key helpers: `cx18_get_card()` indexes the built-in card list; `cx18_get_input()` and `cx18_get_audio_input()` map card tables into `struct v4l2_input`/`struct v4l2_audio` responses.
- Dependencies/integration: uses definitions from `cx18-cards.h`, driver-wide card type IDs, A/V input enums from `cx18-av-core.h`, and external tuner/mux constants like `CS5345_IN_*`.
- Risks/study notes: many entries carry “FIXME” or “experimenters needed” comments, so some tables are best-effort hardware descriptions; DDR and GPIO values are board-critical magic numbers; `video_type - 1` / `audio_type - 1` indexing assumes table constants stay contiguous.
