# Research: sources/bpf-next/drivers/mfd/cs47l24-tables.c

Source group: `group-002286-356903f1fb94`
Grouped report: `Docs/researches/groups/group-002286-356903f1fb94_research.md`

## `sources/bpf-next/drivers/mfd/cs47l24-tables.c`

- Purpose: CS47L24 Arizona-family support tables, covering a small silicon patch, a regmap IRQ description, a large register-default table, and a single exported SPI regmap configuration.
- Important symbols/configuration: `cs47l24_patch()` applies `cs47l24_reva_patch[]`; `cs47l24_irqs[]` populates sparse `ARIZONA_NUM_IRQ` mappings and is wrapped by exported `cs47l24_irq`; `cs47l24_reg_default[]` seeds maple cache state; `cs47l24_is_adsp_memory()` marks DSP2/DSP3 PM/ZM/XM/YM ranges; `cs47l24_spi_regmap` is 32-bit-addressed, 16-bit-value, big-endian SPI with readable/volatile filters and a large max register.
- Dependencies/integration: depends on Arizona core/register headers and a parent `struct arizona`; other drivers can reuse the exported patch, IRQ chip, and SPI regmap when instantiating the device.
- Risks: large handwritten register/filter tables are brittle; only the SPI regmap is visible here, so transport coverage is incomplete in this subset; `CS47L24_NUM_ISR` is defined but unused in the shown code, which may indicate leftover scaffolding.
- Study notes: unlike `cs47l15-tables.c`, this file also exports IRQ topology, not just regmap data; DSP memory is treated as readable/volatile wholesale once the address falls inside the defined ranges.
