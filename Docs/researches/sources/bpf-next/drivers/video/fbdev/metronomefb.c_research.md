# Research: sources/bpf-next/drivers/video/fbdev/metronomefb.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/metronomefb.c`
Framebuffer driver for the Metronome E-Ink controller, built around a board-supplied hardware interface and a firmware waveform file (`metronome.wbf`). Key logic includes waveform validation/decoding in `load_waveform()`, command construction (`metronome_powerup_cmd`, `metronome_config_cmd`, `metronome_display_cmd`), deferred I/O refresh handling, and probe-time setup of VM-backed screen memory plus board-provided DMA-visible “metromem”; dependencies span platform data, firmware loading, DMA, fb deferred I/O, and board callbacks from `video/metronomefb.h`. Risks/study notes: refresh granularity is effectively whole-screen despite pageref tracking, waveform parsing is checksum/bounds sensitive, and the global `user_wfm_size` mutates the expected size table at runtime.
