# Research: sources/bpf-next/sound/soc/qcom/sdw.h

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/sdw.h`
- Purpose: public declarations for Qualcomm SoundWire machine-driver helpers.
- Exports: startup, shutdown, prepare, stream lookup, and hw_free helpers operating on `snd_pcm_substream`.
- Dependencies: includes `<linux/soundwire/sdw.h>` for `struct sdw_stream_runtime`.
- Integration role: consumed by multiple Qualcomm machine drivers.
- Risks / notes: callers must provide their own prepared-state storage and uphold helper sequencing.
