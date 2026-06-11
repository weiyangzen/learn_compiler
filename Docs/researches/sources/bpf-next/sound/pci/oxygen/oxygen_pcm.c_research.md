# Research: sources/bpf-next/sound/pci/oxygen/oxygen_pcm.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen_pcm.c`
Shared ALSA PCM engine for all Oxygen-family devices. It declares hardware capability templates, maps ALSA substreams to chip DMA channels, programs DMA/count/routing/format registers in `*_hw_params`, manages interrupt enabling in `prepare`, and starts/stops grouped streams in `trigger`. Integration depends on `oxygen_model` for rate-specific DAC/ADC programming and on `oxygen_regs.h` for channel/register mapping; risks are format/rate coupling across shared I2S blocks and model-specific capture path distinctions such as SPDIF-vs-I2S or AC'97-vs-I2S reuse of channel B/C.
