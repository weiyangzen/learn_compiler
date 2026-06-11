# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-pcm.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-pcm.c`
- Purpose: ALSA PCM frontend for OXFW devices; derives valid hw params from discovered AV/C stream-format entries.
- Important symbols: `hw_rule_rate()` and `hw_rule_channels()` parse each cached format via `snd_oxfw_stream_parse_format()`; `limit_channels_and_rates()` summarizes supported min/max/rate-bitmask; `limit_to_current_params()` pins capture/playback to current device formation when a shared stream is already reserved.
- Dependencies: Discovered format arrays in `struct snd_oxfw`, `snd_oxfw_stream_get_current_formation()`, `snd_oxfw_stream_reserve/start/stop_duplex()`, and AM824 PCM constraint helper.
- Integration role: Maps AV/C format descriptors into ALSA hw constraints and binds PCM lifecycle to OXFW stream management.
- Risks: `hw_rule_channels()` has unusual duplicate-filter logic and uses `list[count]` before full duplicate scan; correctness depends on format arrays being NULL-terminated and parseable.
- Study notes: Capture and playback `hw_params` are split because stream-format changes are applied per direction on OXFW hardware.
