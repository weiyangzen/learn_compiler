# Research: sources/bpf-next/sound/soc/mxs/mxs-sgtl5000.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/mxs/mxs-sgtl5000.c`
Purpose: MXS machine driver for boards using the SGTL5000 codec. Important symbols: `mxs_sgtl5000_hw_params()` computes codec/sysclk as 512x rate except 96 kHz uses 256x, then sets both codec and SAIF MCLK; two static DAI links split playback and capture across two SAIF controllers; probe resolves `saif-controllers` and `audio-codec` phandles, pre-enables an initial 11.2896 MHz SAIF MCLK, optionally parses `audio-routing`, and registers the card. Dependencies: `mxs-saif` exported MCLK helpers, SGTL5000 codec definitions, and static ASoC link macros. Integration role: board glue between SAIF CPU interfaces and SGTL5000 codec. Risks/study notes: the driver mutates static global card/link structures at probe time and assumes both SAIF phandles plus one codec phandle are present; cleanup relies on explicit `mxs_saif_put_mclk(0)` in failure/remove paths.
