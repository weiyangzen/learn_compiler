# Research: sources/bpf-next/sound/soc/bcm/bcm63xx-i2s-whistler.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/bcm/bcm63xx-i2s-whistler.c`
- Purpose: Broadcom BCM63xx “Whistler” I2S CPU DAI driver, primarily configuring TX/RX blocks and coordinating which side drives bus clocks.
- Important symbols: regmap access policy helpers; `bcm63xx_i2s_startup()` enables data/clock paths and assigns master/slave mode based on the other direction’s current state; `bcm63xx_i2s_hw_params()` sets the I2S clock rate directly from the PCM sample rate.
- Dependencies/integration: depends on shared register definitions and `struct bcm_i2s_priv` from `bcm63xx-i2s.h`, plus external PCM glue via `bcm63xx_soc_platform_probe()/remove()` not shown here.
- Risks: only stereo `S32_LE` is exposed; there is no `.set_fmt`, so bus protocol assumptions are fixed in hardware defaults/other layers; TX/RX mastership handoff is stateful and cross-coupled, so concurrent stream transitions deserve close review.
- Study notes: the controller treats TX and RX as independently capable clock masters, but the driver enforces that only one side should generate bus clocks at a time.
