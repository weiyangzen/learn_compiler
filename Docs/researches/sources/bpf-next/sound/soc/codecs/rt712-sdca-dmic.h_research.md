# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca-dmic.h

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca-dmic.h`
Header for the standalone RT712 DMIC variant: it defines the private structs, SDCA channel IDs, and both 8-bit/16-bit regcache default tables. It configures the initial mute/sample-rate state for FU1E and FU15 channels and the MBQ defaults used by the DMIC regmap in `rt712-sdca-dmic.c`. Study it as the compact hardware schema for the DMIC-only function; the defaults also show this path is strictly 4-channel-oriented.
