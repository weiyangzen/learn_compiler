# Research: sources/bpf-next/sound/soc/ux500/ux500_pcm.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/ux500/ux500_pcm.c`
- Purpose: DMAengine PCM platform wrapper for Ux500 MSP.
- Important symbols: `ux500_pcm_prepare_slave_config()` derives DMA slave config from hw_params and CPU DAI DMA data, forcing 2-byte bus width and burst size 4; `ux500_pcm_register_platform()` / `_unregister_platform()` wrap `snd_dmaengine_pcm_register/unregister`.
- Dependencies/integration: paired with `ux500_msp_dai_of_probe()` which sets DAI DMA addresses; selected by `SND_SOC_UX500_PLAT_DMA`.
- Risks: local constants defining period/buffer limits are unused here, so runtime constraints come from generic DMAengine PCM rather than these file-level numbers.
- Study notes: this file is intentionally thin; most runtime behavior is delegated to generic DMAengine PCM.
