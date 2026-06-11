# Research: sources/bpf-next/drivers/mtd/nand/onenand/generic.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/generic.c`
- Purpose: generic platform-driver glue that maps a memory resource into a `onenand_chip`, scans the device, and registers MTD partitions.
- Important symbols/config: `struct onenand_info` bundles `mtd_info` and `onenand_chip`. `generic_onenand_probe()` allocates the wrapper, reserves/remaps the MMIO range, pulls `mmcontrol` and partition info from `struct onenand_platform_data`, obtains an IRQ, runs `onenand_scan()`, and calls `mtd_device_register()`. `generic_onenand_remove()` releases the scan and MMIO resources.
- Dependencies/integration: depends on platform resources, `onenand_scan()/onenand_release()`, and optional platform partition data. Driver name is `"onenand-flash"`.
- Risks: `generic_onenand_probe()` stores `err = mtd_device_register(...)` but then unconditionally sets drvdata and returns `0`, so registration failure is silently ignored and cleanup is skipped. Probe also requires `platform_get_irq()` success even though the visible code does not otherwise use the IRQ directly.
- Study notes: this is minimal attachment code; the real flash protocol behavior lives in the shared OneNAND core, not here.
