# Research: sources/bpf-next/sound/soc/ti/j721e-evm.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/j721e-evm.c`
Machine driver for TI J721E/J7200 CPB and optional IVI audio boards. It builds `snd_soc_card`/`snd_soc_dai_link` objects from DT phandles, wires DAPM widgets/routes for PCM3168A codecs, and shares per-domain clock/rate state via `struct j721e_audio_domain` inside `struct j721e_priv`. Key logic is `j721e_configure_refclk()` selecting 48k/44.1k PLL parents and SCKI ratios, `j721e_audio_*` ops enforcing one sample-rate across active domains, and `j721e_soc_probe_{cpb,ivi}()` assembling links/config prefixes. Dependencies are ASoC core, common clock framework, OF, and `davinci-mcasp.h` (`MCASP_CLK_HCLK_AUXCLK`). Main risks: mixed-domain concurrency relies on mutexed shared `rate`/`active` bookkeeping; clock parent/rate changes assume both codec and McASP can be reparented together; IVI codec-b is optional in DT, so topology differs by presence. Study notes: link `id` doubles as audio-domain index, `codec_conf` prefixes drive DAPM/control naming, and rate limits come from actual parent PLL rates if discoverable.
