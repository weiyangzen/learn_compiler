# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_sdca_jack_common.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_sdca_jack_common.c`
This is the shared SDCA-era Realtek jack helper for RT711/712/713/721/722. It combines pre-probe property injection (`rt_sdca_jack_add_codec_device_props()`), route selection by `component->name_prefix`, shared jack/button setup in `asoc_sdw_rt_sdca_jack_rtd_init()`, and device-reference lifecycle in `asoc_sdw_rt_sdca_jack_init()/exit()`; `need_sdca_suffix[]` preserves old user-space naming by appending `-sdca` for `rt711` and `rt713`. Key risk: `init()` always stores a `headset_codec_dev` reference, but `exit()` returns early without `put_device()` when `SOC_SDW_JACK_JDSRC(ctx->mc_quirk)` is unset, which makes lifetime handling notably asymmetric.
