# Research: sources/bpf-next/drivers/mfd/motorola-cpcap.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/motorola-cpcap.c`
- Motorola CPCAP PMIC core over SPI: initializes a 16-bit little-endian regmap, checks vendor/revision, builds three regmap IRQ chips covering macro and banked interrupts, exposes `cpcap_sense_virq()`, and registers child blocks like ADC, battery, charger, regulators, RTC, power button, USB PHY, LEDs, and codec.
- Integration depends heavily on regmap IRQ infrastructure and CPCAP register definitions from public headers. Risks/study notes: support is explicitly gated to revision `>= 2.1`, the first two regmap IRQ chips both use the name `"cpcap-m2"` (likely harmless but confusing), and the SPI parent clears DMA masks so children do not inherit DMA assumptions from the bus.
