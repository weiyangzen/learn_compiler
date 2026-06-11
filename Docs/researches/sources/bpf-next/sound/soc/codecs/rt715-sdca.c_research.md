# Research: sources/bpf-next/sound/soc/codecs/rt715-sdca.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt715-sdca.c`
- Purpose: RT715 SDCA-era ASoC codec implementation for capture-only SoundWire paths. It defines ALSA controls, DAPM graph, DAIs, stream setup, and device/runtime init.
- Important symbols: `rt715_sdca_index_{read,write,update_bits}()` access vendor indexed MBQ registers via `(nid << 20) | reg`; `rt715_sdca_vol_gain()`, `rt715_sdca_boost_gain()`, and `rt715_sdca_get_gain()` convert ALSA control values to SDCA register encodings; `rt715_sdca_*_put/get()` handlers cover 2/4/8-channel gain and mute control families.
- Configuration/data model: mixer controls are declared with SDCA register macros such as `SDW_SDCA_CTL(...)`; DAPM routes map analog inputs through `ADC 22/23/24/25 Mux` to `DP4TX` and `DP6TX`; `pcm_hw_params()` selects SoundWire port `6` for `RT715_AIF1` and `4` for `RT715_AIF2`, then programs SDCA sample-frequency indices.
- Dependencies: Linux `regmap`, ASoC control/DAPM APIs, SoundWire stream APIs, and constants from `rt715-sdca.h`. It uses two register spaces: `regmap` for standard SDCA controls and `mbq_regmap` for 16-bit vendor/private controls.
- Integration role: registered by `rt715_sdca_init()` as an ASoC component/DAI pair; `rt715_sdca_io_init()` performs hardware-side first attach programming and is expected to be called from the SoundWire transport driver.
- Risks: mux dispatch depends on `strstr()` over control names; many preset/event writes ignore return codes; cached `kctl_*_orig` arrays track userspace values rather than confirmed hardware state; supported rates in `pcm_hw_params()` are broader than DAI-advertised `RT715_STEREO_RATES`, so integration must rely on the DAI constraint layer.
- Study notes: compare this file with `rt715.c` to see the migration from HDA-verb programming to SDCA entity/control programming; track `hw_init` vs `first_hw_init` because power-management behavior depends on both.
