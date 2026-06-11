# Research: sources/bpf-next/sound/soc/ti/edma-pcm.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/edma-pcm.c`
- Purpose: Generic TI eDMA-backed DMAengine PCM platform driver wrapper.
- Important symbols: `edma_pcm_hardware` supports pause/resume, no-period-wakeup, up to 128 KiB buffers and up to 19 periods; `edma_pcm_platform_register()` uses a fixed config for OF devices or injects `"tx"`/`"rx"` channel names for non-DT users.
- Dependencies: DMAengine PCM core.
- Integration role: Shared PCM backend for TI CPU DAI drivers such as `davinci-i2s.c` and `davinci-mcasp.c` when EDMA is selected.
- Risks: non-DT path hardcodes channel names and assumes the DMAengine provider matches them.
- Study notes: deliberately modeled after Tegra PCM but simplified to registration only.
