# Research: sources/bpf-next/include/dt-bindings/display/tda998x.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/display/tda998x.h`
Purpose: tiny enum for TDA998x audio input mode selection. Important symbols are `TDA998x_SPDIF` and `TDA998x_I2S`. Dependencies/integration: DT properties likely use these values to tell the HDMI transmitter driver which audio interface is wired. Risks/study notes: only two modes exist here; misuse is binary but hardware-visible.
