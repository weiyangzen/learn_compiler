# Research: sources/bpf-next/arch/arm/mach-shmobile/regulator-quirk-rcar-gen2.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/regulator-quirk-rcar-gen2.c`
Boot-time quirk for certain R-Car Gen2 boards that share one IRQ line across multiple Dialog PMICs; it discovers matching DT nodes, detects shared IRQ phandles, and masks PMIC interrupts over I2C before drivers bind. Key integration points are the i2c bus notifier and `IRQC_MONITOR` polling; main risks are assuming all affected PMICs sit on the same I2C bus and that the quirk can safely tear itself down once IRQ2 deasserts.
