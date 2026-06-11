# Research: sources/bpf-next/drivers/hwmon/da9052-hwmon.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/da9052-hwmon.c`
- Purpose: hwmon driver for the Dialog DA9052 PMIC ADC/TSI block, exposing multiple voltage/current/temperature channels and optionally repurposing touchscreen inputs as ADC channels.
- Important symbols/config: per-channel conversion helpers (`volt_reg_to_mv`, `input_reg_to_mv`, `vbbat_reg_to_mv`), TSI manual-read path using `DA9052_TSI_CONT_B_REG` plus `tsidone` completion/IRQ, and conditional attribute visibility via `da9052_channel_is_visible()` based on `dlg,tsi-as-adc`.
- Integration/risk/study notes: depends on DA9052 MFD helpers, regulator `tsiref`, PMIC IRQs, and parent property configuration; it registers a static attribute group rather than hwmon callback tables. Risks are mode conflicts when touchscreen pins are reused as ADCs, manual enable/disable sequencing around VDDOUT/TSI reads, and weak cleanup/error handling around some direct register writes.
