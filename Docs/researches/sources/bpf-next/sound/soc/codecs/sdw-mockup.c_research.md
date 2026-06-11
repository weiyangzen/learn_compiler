# Research: sources/bpf-next/sound/soc/codecs/sdw-mockup.c

Source group: `group-004319-e06129c17103`
Grouped report: `Docs/researches/groups/group-004319-e06129c17103_research.md`

## `sources/bpf-next/sound/soc/codecs/sdw-mockup.c`
Purpose: Minimal mock SoundWire codec used for host-driven tests, not real hardware functionality. Important symbols: `struct sdw_mockup_priv`, `sdw_mockup_pcm_hw_params()` and `sdw_mockup_pcm_hw_free()` for SoundWire stream membership, fixed port property construction in `sdw_mockup_read_prop()`, and hardcoded DAI exposing DP1 playback and DP8 capture. Integration: the driver marks the slave as `is_mockup_device`, publishes trivial slave ops, and registers one ASoC component so SoundWire host/controller tests can exercise stream setup without device-side intelligence. Risks/study notes: most callbacks are stubs returning success, so it validates topology/control flow more than device behavior; port maps are intentionally arbitrary; missing checks beyond stream/slave presence mean this is not a compliance reference.
