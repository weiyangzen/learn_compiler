# Research: sources/bpf-next/sound/soc/fsl/mpc5200_psc_i2s.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/mpc5200_psc_i2s.c`
- Purpose: I2S CPU DAI driver for MPC5200 PSC in codec/I2S mode, built on the shared DMA component.
- Important symbols: `PSC_I2S_RATES`, `PSC_I2S_FORMATS`, `psc_i2s_hw_params()`, `psc_i2s_set_sysclk()`, `psc_i2s_set_fmt()`, and `psc_i2s_of_probe()/remove()`.
- Dependencies/integration: depends on `mpc5200_audio_dma_create()`, PSC SICR register programming, and one registered DAI `mpc5200-psc-i2s.0`.
- Risks/study notes: only clock-slave operation is accepted by `set_sysclk()`, and `set_fmt()` accepts only plain `SND_SOC_DAIFMT_I2S`. Probe contains extra synchronization logic around frame sync due to documented DMA errata.
