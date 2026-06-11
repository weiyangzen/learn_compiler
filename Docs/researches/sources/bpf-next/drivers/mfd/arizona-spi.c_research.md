# Research: sources/bpf-next/drivers/mfd/arizona-spi.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/arizona-spi.c`
- Purpose: SPI transport frontend for Arizona devices, with substantial ACPI board-quirk support.
- Important symbols: ACPI GPIO mappings/lookups, `arizona_spi_acpi_{windows,android,probe}()`, AOSP headset-button ranges, main `arizona_spi_probe()`.
- Dependencies/config: SPI regmap configs per type, optional ACPI companion handling, OF and ACPI match tables, reuse of `arizona_pm_ops`.
- Integration role: selects SPI regmap by matched family, optionally patches platform data from ACPI/board quirks, then delegates all hardware bring-up to `arizona_dev_init()`.
- Risks: ACPI paths encode platform assumptions such as forced `IRQF_TRIGGER_LOW`, fixed debounce, and headset mappings; wrong firmware tables can still require driver-side correction.
- Study notes: unlike the I2C frontend, this file owns meaningful policy for x86 tablet ACPI environments.
