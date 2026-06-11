# Research: sources/bpf-next/sound/soc/adi/axi-i2s.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/adi/axi-i2s.c`
Purpose: ASoC CPU DAI driver for the ADI AXI-I2S softcore, using MMIO regmap plus DMAengine PCM.

- Important symbols: register constants for reset/control/clock/FIFOs, `struct axi_i2s`, DAI ops (`axi_i2s_trigger`, `axi_i2s_hw_params`, `axi_i2s_startup`, `axi_i2s_shutdown`), OF parser `axi_i2s_parse_of()`, and probe/remove hooks.
- Dependencies: device tree `dma-names` determines capture/playback capability; requires `"axi"` and `"ref"` clocks, regmap MMIO, and DMAengine PCM registration.
- Integration role: probe builds one `snd_soc_dai_driver`, fills playback/capture capabilities and DMA addresses from discovered resources, constrains sample rates with a `snd_ratnum` derived from `clk_ref`, then registers component + DMAengine PCM.
- Risks: `axi_i2s_dai` is a static global mutated at probe time, so multiple instances with different capabilities could interfere; clock divider math assumes a fixed 64-bit frame; only 32-bit sample formats are exposed.
- Study notes: startup resets the relevant FIFO and constrains rates, `hw_params` programs word size/divider, and trigger only toggles TX/RX enable bits.
