# Research: sources/bpf-next/sound/soc/ti/omap-mcbsp.h

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-mcbsp.h`
Public McBSP API header for machine drivers and peer code. It exposes sysclk source IDs, divider IDs, and the sidetone control helper `omap_mcbsp_st_add_controls()`. Integration role is small but important: machine drivers like Pandora/RX51 call these constants through `snd_soc_dai_set_sysclk()` / `set_clkdiv()`. Risk is API narrowness: only documented divider is `OMAP_MCBSP_CLKGDV`, and callers must already understand driver ordering constraints. Study notes: comments make clear these IDs target the sample-rate generator, not generic clock tree nodes.
