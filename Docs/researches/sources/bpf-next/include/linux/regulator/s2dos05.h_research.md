# Research: sources/bpf-next/include/linux/regulator/s2dos05.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/regulator/s2dos05.h`
Purpose: Samsung S2DOS05 PMIC definition header describing register map, regulator IDs, IRQ masks, voltage ranges/steps, enable bits, delays, and regulator counts. Important configuration symbols include `enum S2DOS05_reg`, `enum S2DOS05_regulators`, `S2DOS05_*_VSEL_MASK`, enable masks, ramp/enable timing, and voltage table sizes. The integration role is the same as other regulator headers: provide a shared hardware contract for the core driver, likely for `regmap`-based register access and regulator framework descriptors. Risks: register enum values mix implicit sequencing with explicit holes (`IRQ_MASK = 0x0D`, `OCL = 0x10`), so code must not assume a dense map.
