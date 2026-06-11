# Research: sources/bpf-next/drivers/gpio/gpio-pmic-eic-sprd.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pmic-eic-sprd.c`
Spreadtrum PMIC EIC driver exporting a single 16-line input-only bank with optional debounce and nested IRQ delivery from a parent regmap-backed PMIC block. `struct sprd_pmic_eic` caches interrupt enable/type/trigger bits in `reg[]`, uses bus lock/unlock hooks to batch register writes, and emulates edge IRQs by toggling the underlying level trigger after each interrupt in `sprd_pmic_eic_toggle_trigger()`. Integration is a platform child that gets its `regmap` from the parent and its base offset from DT `reg`; the big visible risk is that `reg[]` is typed as `u8` while GPIO offsets run to 15, so `BIT(offset)` updates above 7 truncate and break cached IRQ state for the upper half of the bank.
