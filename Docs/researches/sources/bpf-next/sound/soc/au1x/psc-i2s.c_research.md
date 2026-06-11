# Research: sources/bpf-next/sound/soc/au1x/psc-i2s.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/psc-i2s.c`
- Purpose: PSC-based I2S CPU DAI driver for Au12x0/Au1550, with both playback and capture and late hardware bring-up.
- Important symbols: `au1xpsc_i2s_set_fmt()` translates format/inversion/mastering into `PSC_I2SCFG_*`; `au1xpsc_i2s_configure()` enables the PSC and waits for `SR/DR`; `au1xpsc_i2s_start/stop()` manage FIFO clear, stream start/stop, and PSC suspend when both sides are idle.
- Dependencies/integration: relies on PSC MMIO plus DMA resources; probe preselects PSC I2S mode and leaves final readiness checks until trigger time because external clocks may be absent while idle.
- Risks: file header says only slave mode is supported, but `set_fmt()` visibly accepts both codec-provider and codec-consumer clocking, so comments and behavior are not fully aligned; stream start waits with large polling loops and returns `-ETIMEDOUT` on missing clocks.
- Study notes: the late-configuration design is intentional and important; ASoC power management may shut down the codec clock source until the stream is actually triggered.
