# Research: sources/bpf-next/sound/soc/adi/axi-spdif.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/adi/axi-spdif.c`
Purpose: ASoC playback-only driver for the ADI AXI SPDIF transmitter softcore.

- Important symbols: register/bitfield constants, `struct axi_spdif`, DAI ops for trigger/startup/shutdown/hw_params, and probe/remove logic.
- Dependencies: `"axi"` and `"ref"` clocks, regmap MMIO, DMAengine PCM, and DT compatible `"adi,axi-spdif-tx-1.00.a"`.
- Integration role: exposes a playback DAI with 2-channel `S16_LE`; probe computes DMA FIFO address and a rational-rate constraint from `clk_ref/128`, registers the component, and attaches generic DMAengine PCM.
- Risks: only sample rates matching the rational clock constraint are usable; sample-frequency status bits are only specialized for 32/44.1/48 kHz, all others map to “N/A”; the static global DAI pattern has the same multi-instance caveat as `axi-i2s.c`.
- Study notes: unlike the I2S driver, SPDIF startup also sets `TXEN`, while trigger toggles `TXDATA` separately.
