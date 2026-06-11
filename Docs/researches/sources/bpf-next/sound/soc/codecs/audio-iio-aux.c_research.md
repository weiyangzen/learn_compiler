# Research: sources/bpf-next/sound/soc/codecs/audio-iio-aux.c

Source group: `group-004272-dd89cbd746c0`
Grouped report: `Docs/researches/groups/group-004272-dd89cbd746c0_research.md`

## `sources/bpf-next/sound/soc/codecs/audio-iio-aux.c`
- Purpose: generic glue driver that exposes IIO channels as simple ALSA SoC auxiliary controls plus a tiny DAPM path per channel.
- Important symbols/config: `struct audio_iio_aux_chan` stores IIO handle, mixer name, min/max raw range, and optional inverted control semantics; `audio_iio_aux_*_volsw()` maps ALSA mixer values to raw IIO reads/writes; `audio_iio_aux_probe()` reads `io-channel-names` and optional `snd-control-invert-range`.
- Dependencies/integration: depends on the IIO consumer API and ASoC component/DAPM APIs. It registers as a platform driver matched by `compatible = "audio-iio-aux"` and creates controls/widgets dynamically during component probe.
- Risks: `widgets[]` and `routes[]` are global static scratch buffers reused for every channel; the comment says ASoC copies them under `client_mutex`, so correctness depends on that internal guarantee. Probe also writes each channel to an initial min/max-derived raw value, which is a visible hardware side effect.
- Study notes: useful as a minimal pattern for “non-codec hardware surfaced as ALSA controls”. The inverted-range handling is the main semantic twist.
