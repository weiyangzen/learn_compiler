# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-audio-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-g12a-audio-reset.h`
Purpose: Meson G12A/SM1 audio reset IDs. Important symbols: TDM/PDM, TODDR/FRDDR, SPDIF, EQ/DRC, resample, DDR arbiter, power detect, HDMI TX, plus SM1-only tail entries. Dependencies: none. Integration: DTS reset consumers within the audio subsystem use these IDs. Risks/study: later IDs are marked “SM1 added resets,” so not every consumer applies across all compatibles.
