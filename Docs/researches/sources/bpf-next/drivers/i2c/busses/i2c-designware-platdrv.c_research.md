# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-platdrv.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-platdrv.c`
- Purpose: generic platform-device frontend for DW I2C with OF/ACPI matching, optional semaphore probing, reset/clock setup, and runtime PM enablement.
- Important symbols/configuration: match-data flags drive `ACCESS_NO_IRQ_SUSPEND`, `ACCESS_INTR_MASK`, and `ARBITRATION_SEMAPHORE`; `dw_i2c_plat_request_regs()` supports either direct MMIO or parent regmap-backed access for specific models; `i2c_dw_probe_lock_support()` walks the semaphore callback table.
- Dependencies: platform resources, reset/clock frameworks, firmware properties, DMI quirk for HWMON class, and both BayTrail/AMD PSP lock-support plugins.
- Integration role: main non-PCI instantiation path for DW controllers in DT/ACPI systems.
- Risks: probe order matters because register access, firmware timing parsing, lock support, and clock preparation are interdependent; there is an explicit assumption that runtime PM is disabled before enabling it; a property override (`wx,i2c-snps-model`) can replace match-data-derived flags.
