# Research: sources/bpf-next/drivers/i2c/busses/i2c-ali15x3.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ali15x3.c`
Purpose: SMBus host driver for ALI M1541/M1543C/M1533-era southbridges. It handles optional forced base-address initialization, controller enabling, SMBus command setup, and polling completion.

Important symbols: `force_addr` module parameter, `ali15x3_setup()`, `ali15x3_transaction()`, `ali15x3_access()`, and singleton `ali15x3_adapter`. Dependencies: PCI config writes to unlock/set base registers, ACPI region checks, port I/O, I2C core. Integration role: older ALI SMBus support alongside the related `ali1535` and `ali1563` drivers. Risks/study notes: manual `force_addr` can override BIOS setup; the driver assumes only one controller instance; collision and no-response are collapsed into one status bit just like the 1535 variant.
