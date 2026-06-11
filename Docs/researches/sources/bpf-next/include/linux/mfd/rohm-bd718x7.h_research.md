# Research: sources/bpf-next/include/linux/mfd/rohm-bd718x7.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd718x7.h`
Defines the BD71837/BD71847 PMIC register map, regulator indices, voltage-selector sizes, IRQ bits, and power/reset state fields. Key symbols are the shared `BD718XX_REG_*` addresses, per-chip voltage table sizes/masks (`BD71837_*`, `BD71847_*`), regulator IDs, and power-button/poweroff timing enums used by MFD, regulator, and power-key/reset flows. Dependencies are `regmap` plus `rohm-generic.h`; risk is high coupling to datasheet bit layouts, especially mixed shared/per-chip registers and reused bit values across different status/mask registers.
