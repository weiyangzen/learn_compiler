# Research: sources/bpf-next/sound/soc/sophgo/cv1800b-sound-dac.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sophgo/cv1800b-sound-dac.c`
- Purpose: internal DAC codec driver for CV1800B/SG2002, exposing a playback DAI and programming playback-side MMIO state.
- Important symbols/config: supports stereo, 48 kHz, 16-bit playback only; `cv1800b_dac_mute()` uses overwrite bits in `CV1800B_TXDAC_ANA2`; `.hw_params()` hardcodes decimation and startup delay.
- Dependencies/integration/risks: integrates as a simple MMIO codec component with no mixer controls. Visible risks: the driver relies on vendor-tuned constants, lacks runtime-configurable volume/mute kcontrols, and rejects any non-48 kHz stream.
