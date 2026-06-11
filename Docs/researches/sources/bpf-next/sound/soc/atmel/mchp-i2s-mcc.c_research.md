# Research: sources/bpf-next/sound/soc/atmel/mchp-i2s-mcc.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/atmel/mchp-i2s-mcc.c`
- Purpose: ALSA SoC CPU DAI driver for Microchip multi-channel I2S/TDM controller, with DMAengine playback/capture, clock selection, TDM slot setup, and stop-drain interrupt handling.
- Important symbols: dense register/bitfield map for `MRA/MRB/CR/SR`; `struct mchp_i2s_mcc_dev` holds clock state, DMA config, format, TDM geometry, and ready waitqueues; SoC match data distinguishes `sam9x60` vs `sama7g5` (`data_pin_pair_num`, `has_fifo`).
- Dependencies/integration: platform driver with OF compatibles, `regmap`, `clk`, IRQ, `snd_soc_dai_ops`, and `snd_dmaengine_pcm`; machine drivers are expected to call `.set_fmt`, `.set_sysclk`, `.set_bclk_ratio`, `.set_tdm_slot` before `hw_params`.
- Risks: `gclk` is treated as optional in probe, but divider search uses `clk_round_rate(dev->gclk, ...)` without a null guard in master-clock paths; `MRA` write failure unwinds `gclk_use`, but `MRB` write failure does not; stop completion depends on interrupt-driven ready signaling and times out after 500 ms.
- Study notes: `hw_params` is the main policy hub; it derives bus format, channel/pin mapping, DMA chunk size, and source clock divisors, then rejects runtime reconfiguration if the controller is already active.
