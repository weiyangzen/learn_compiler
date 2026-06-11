# Research: sources/bpf-next/sound/soc/codecs/rt1318-sdw.c

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1318-sdw.c`
- Purpose: SDCA SoundWire driver for RT1318 with playback and feedback capture, plus sample-rate programming through SDCA control space.
- Important symbols/config: `rt1318_blind_write[]` is a large attach-time patch; `rt1318_sdw_hw_params()` manually fills `sdw_stream_config`/`sdw_port_config`, supports playback on port 1 and capture on port 2, and writes `RT1318_SDCA_CTL_SAMPLE_FREQ_INDEX`; `rt1318_read_prop()` advertises one sink and one source port.
- Dependencies/integration: depends on `rt1318-sdw.h` SDCA/control constants, ALSA SoC, SoundWire, runtime PM; component probe only resumes PM and does not parse DT or apply extra board parameters.
- Risks: stream config is built manually rather than via `snd_sdw_params_to_config()`, so format/rate mapping is duplicated here; init is blind-write-heavy and does not check device status beyond attach; resume waits for reattach but otherwise assumes regcache replay is sufficient.
- Study notes: unlike RT1316, this driver programs sample frequency explicitly per stream and supports a broader rate set up to 192 kHz, making `rt1318_sdw_hw_params()` the main behavior hotspot.
