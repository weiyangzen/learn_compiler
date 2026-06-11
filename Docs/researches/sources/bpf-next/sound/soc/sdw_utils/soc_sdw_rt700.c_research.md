# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt700.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt700.c`
Purpose and structure mirror RT5682, but for RT700. `rt700_map` exposes `"Headphones"`, `"Speaker"`, and `"AMIC"`; `asoc_sdw_rt700_rtd_init()` updates `card->components` to `hs:rt700`, adds routes, creates the shared headset jack, maps button keys, and calls `snd_soc_component_set_jack()`. Integration role is headset/speaker graph hookup for RT700-specific widget names; risk is reliance on those exact names and the lack of any device-property quirk path in this helper.
