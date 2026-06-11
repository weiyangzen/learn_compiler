# Research: sources/bpf-next/sound/soc/stm/stm32_adfsdm.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_adfsdm.c`
- Purpose: STM32 DFSDM ASoC capture driver that converts IIO callback-buffer samples into an ALSA PCM ring buffer. Important pieces are `struct stm32_adfsdm_priv`, the IIO callback path, trigger/open/pointer ops, and the single-channel DAI definition.
- Dependencies/integration: tightly coupled to the IIO DFSDM ADC stack through `iio_channel_*cb()` and `stm32_dfsdm_get_buff_cb()/release_buff_cb()`, while separately registering an ASoC DAI component plus a PCM platform component.
- Risks/study notes: `stm32_afsdm_pcm_cb()` uses the raw callback `size` when deciding period elapsed even after 32->16 conversion, so wakeup timing can be format-sensitive; `stm32_adfsdm_probe()` manually allocates and adds a `snd_soc_component`, which is less typical than the devm registration used elsewhere; `set_sysclk()` writes a fixed-size string buffer to IIO ext-info and checks against `sizeof(str_freq)`, not the actual formatted length.
