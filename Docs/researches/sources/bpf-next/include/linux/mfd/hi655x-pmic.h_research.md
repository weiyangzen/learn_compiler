# Research: sources/bpf-next/include/linux/mfd/hi655x-pmic.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/hi655x-pmic.h`
Purpose: core definitions for Hi655x PMIC parent and interrupt layout. Important symbols: 4-byte stride/address helpers, IRQ register bases, 32 total IRQs, version register range, named interrupt bit positions and masks for key VSYS/thermal/power-on events, and `struct hi655x_pmic` with device, regmap, GPIO descriptor, version, and regmap-IRQ data. Dependencies/integration: depends on GPIO consumer and regmap IRQ infrastructure; this is a parent-state header for downstream regulators and interrupt consumers. Risks/study notes: the IRQ names are hard-coded to one status byte’s bit assignments, while `HI655X_NR_IRQ` is broader, so consumers need driver-side mapping tables not visible here.
