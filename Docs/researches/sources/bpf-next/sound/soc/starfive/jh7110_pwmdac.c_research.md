# Research: sources/bpf-next/sound/soc/starfive/jh7110_pwmdac.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/starfive/jh7110_pwmdac.c`
- Purpose: JH7110 PWM-DAC playback-only CPU DAI driver. Core pieces are the CTRL register bitfield definitions, `struct jh7110_pwmdac_cfg`, DMA data setup in `jh7110_pwmdac_init_params()`, and the trigger/hw_params/runtime-PM paths.
- Dependencies/integration: matched by `"starfive,jh7110-pwmdac"`, depends on APB/core clocks, reset control, generic DMAengine PCM, and ASoC component/DAI registration. `snd_soc_dai_init_dma_data()` wires playback DMA directly to the PWM-DAC write-data register.
- Risks/study notes: only S16_LE playback is exposed; supported sample rates are hard-coded to specific `cnt_n` and core clock targets; power management only saves/restores `CTRL`, so correctness depends on register self-reset or unused state elsewhere.
