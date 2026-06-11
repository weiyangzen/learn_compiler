# Research: sources/bpf-next/sound/soc/adi/Kconfig

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/adi/Kconfig`
Purpose: Kconfig for Analog Devices softcore ASoC CPU DAIs.

- Important config: `SND_SOC_ADI_AXI_I2S` and `SND_SOC_ADI_AXI_SPDIF`, both selecting `SND_SOC_GENERIC_DMAENGINE_PCM` and `REGMAP_MMIO`.
- Integration role: exposes two simple platform drivers for ADI FPGA/soft IP blocks.
- Dependencies: build assumes MMIO register access via regmap and DMAengine PCM backend support.
- Risks: there are no platform-specific dependency guards besides the selected support pieces; correctness depends on matching device tree compatibles.
- Study notes: these options directly map to `axi-i2s.c` and `axi-spdif.c`.
