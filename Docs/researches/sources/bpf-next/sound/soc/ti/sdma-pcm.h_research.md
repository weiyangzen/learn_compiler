# Research: sources/bpf-next/sound/soc/ti/sdma-pcm.h

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/sdma-pcm.h`
Tiny build-time wrapper for `sdma_pcm_platform_register()`. When `CONFIG_SND_SOC_TI_SDMA_PCM` is disabled it returns `-ENODEV`, letting dependent CPU DAIs compile without stub logic elsewhere. Integration role is conditional linking. Risk: callers must tolerate `-ENODEV` during probe if Kconfig combinations are wrong. Study notes: unlike the UDMA stub, this one returns failure rather than success.
