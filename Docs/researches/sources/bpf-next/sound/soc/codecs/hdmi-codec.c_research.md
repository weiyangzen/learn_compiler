# Research: sources/bpf-next/sound/soc/codecs/hdmi-codec.c

Source group: `group-004288-e21ad405429a`
Grouped report: `Docs/researches/groups/group-004288-e21ad405429a_research.md`

## `sources/bpf-next/sound/soc/codecs/hdmi-codec.c`
- **Purpose:** Generic ASoC HDMI/DisplayPort codec shim that turns parent HDMI encoder callbacks (`struct hdmi_codec_pdata.ops`) into ALSA DAIs, controls, ELD handling, IEC958 status handling, DAPM widgets, and jack reporting.
- **Important symbols/config:** `struct hdmi_codec_priv` is the core state carrier: platform ops/data copy, raw/parsing ELD, channel-map control state, mutex/busy flag, IEC958 status bytes, jack/proc state. `hdmi_codec_stereo_chmaps`, `hdmi_codec_8ch_chmaps`, and `hdmi_codec_channel_alloc[]` encode CEA speaker/channel-allocation policy. `HDMI_RATES`, `I2S_FORMATS`, `SPDIF_FORMATS`, and `hdmi_codec_formats` define runtime capabilities.
- **Dependencies:** Uses ALSA SoC core, PCM chmap helpers, IEC958 helpers, DRM ELD parsing/allocation helpers, and the external HDMI codec ABI from `<sound/hdmi-codec.h>`. The actual hardware work is delegated to parent driver callbacks such as `audio_startup`, `get_eld`, `hw_params`, `prepare`, `mute_stream`, `hook_plugged_cb`, `get_dai_id`.
- **Integration role:** Registers one or two DAIs dynamically (`i2s-hifi`, `spdif-hifi`) based on platform data, exposes PCM controls (`IEC958`, `ELD`, chmap), constrains playback from ELD at startup, and forwards stream format/infoframe state via `struct hdmi_codec_params`.
- **Risks:** Stream concurrency is intentionally limited to one active stream via `busy`. `hdmi_codec_startup()` calls `audio_startup()` before `get_eld()` / ELD constraints; on later failure it exits without calling `audio_shutdown()`, so cleanup depends on parent-driver tolerance. `chmap_idx` stores a CA ID and is later used as an index into `hdmi_codec_8ch_chmaps`; this works only because that table is ordered by CA ID.
- **Study notes:** `hdmi_codec_fill_codec_params()` is the key handoff point: it derives speaker allocation from ELD plus IEC958 non-audio state, initializes the HDMI audio infoframe, and updates ALSA channel-map exposure. `plugged_cb()` plus `set_jack()` show the hotplug path.
