# Research: sources/bpf-next/include/sound/sdw.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdw.h`
- Purpose: tiny ALSA-to-SoundWire helper header.
- Important symbols/config: the only implementation is `snd_sdw_params_to_config()`, which maps PCM `hw_params` into `sdw_stream_config` and `sdw_port_config` by copying rate/channel/bit-width, deriving `SDW_DATA_DIR_RX/TX` from playback/capture, and setting `ch_mask = GENMASK(ch_count - 1, 0)`.
- Dependencies/integration/risk: depends on SoundWire core and ALSA PCM headers; intended as a convenience helper for simple SoundWire stream setup. Study note: it deliberately leaves the port number unset and only covers a basic mapping, so complex drivers still need manual configuration.
