# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca-sdw.h

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca-sdw.h`
Register-default tables for the RT712 full SDCA transport. These defaults seed both the 8-bit SDCA/control regmap and the 16-bit MBQ regmap, covering FU mute defaults, sample-rate indices, power-state defaults, vendor setup words, and playback/capture volume slots across jack, mic-array, and amp functions. Integration role is purely cache/bootstrap, but it is ABI-relevant because resume behavior and first-sync assumptions come directly from these tables.
