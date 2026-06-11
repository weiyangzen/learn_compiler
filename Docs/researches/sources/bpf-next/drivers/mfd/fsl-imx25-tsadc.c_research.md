# Research: sources/bpf-next/drivers/mfd/fsl-imx25-tsadc.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/fsl-imx25-tsadc.c`
- Purpose: MFD core for the i.MX25 touchscreen/ADC block, providing regmap, internal IRQ domain, clock divider setup, and child population.
- Important symbols/config: `mx25_tsadc_regmap_config` is simple 32-bit stride-4 MMIO; chained parent IRQ demuxes `MX25_TGSR_GCQ_INT` and `MX25_TGSR_TCQ_INT` into a two-line domain.
- Dependencies/integration: needs `"ipg"` clock, one MMIO resource, one parent IRQ, and DT child nodes populated via `devm_of_platform_populate()`.
- Risks: clock rate is used to compute divider before any explicit clock prepare/enable in this file; IRQ domain uses fixed hwirq indices `0` and `1`, so children must match that convention.
- Study notes: setup programs the ADC clock to stay below 1.75 MHz and leaves the block in power-save mode with internal reference enabled.
