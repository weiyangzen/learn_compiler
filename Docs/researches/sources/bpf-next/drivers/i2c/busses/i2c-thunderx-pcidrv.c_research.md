# Research: sources/bpf-next/drivers/i2c/busses/i2c-thunderx-pcidrv.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-thunderx-pcidrv.c`
- Purpose: PCI front-end for Cavium/Marvell ThunderX TWSI I2C hardware, delegating protocol mechanics to the shared Octeon I2C core.
- Important symbols/config: Probe allocates `struct octeon_i2c`, fills ThunderX-specific register offsets, enables the PCI device and BAR mapping, sets clock/reference frequency defaults, wires ThunderX interrupt enable/disable callbacks, initializes the low-level core with `octeon_i2c_init_lowlevel()`, sets bus frequency via `octeon_i2c_set_clock()`, and registers an adapter using `octeon_i2c_xfer`. Optional SMBus alert setup parses an OF IRQ and creates an ARA client.
- Dependencies/integration: Depends heavily on `i2c-octeon-core.h` for data structure layout, ISR, transfer logic, recovery info, and clock programming; also uses PCI MSI-X, optional clock framework, firmware properties, and DT-only SMBus-alert setup.
- Risks/study notes: Most behavior lives outside this file in the Octeon core, so this file is mainly about resource plumbing and platform-specific interrupt/clock setup. ACPI SMBus-alert support is explicitly missing. Frequency selection has an OTX2-specific override when low-speed mode is detected.
