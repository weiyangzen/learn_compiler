# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-av-audio.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-audio.c`
- Purpose: low-level CXADEC/CX25840-derived audio decoder control for cx18 AV block.
- Important symbols: `set_audclk_freq()` writes large PLL/src/mclk programming tables for 32/44.1/48 kHz and serial-vs-analog input modes; `cx18_av_audio_set_path()` switches between serial and analog-demod paths and coordinates microcontroller/reset; control helpers implement volume/bass/treble/balance/mute; `cx18_av_s_clock_freq()` and `cx18_av_audio_ctrl_ops` expose these to V4L2.
- Dependencies: direct AV register access helpers from `cx18-av-core.c`, AV state in `cx->av_state`, V4L2 controls.
- Integration role: owns audio clocking and user-facing audio controls for the on-chip AV decoder.
- Risks: register tables are hand-derived and hardware-sensitive; mute behavior differs significantly between serial and analog modes due to microcontroller interference; only three sample rates supported.
- Study notes: comments explain the crystal/PLL math and are essential context for sync/clock issues.
