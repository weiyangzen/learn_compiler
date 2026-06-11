# Research: sources/bpf-next/drivers/misc/pvpanic/pvpanic-mmio.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic-mmio.c`
- Purpose: MMIO/IO-port transport for pvpanic via platform devices.
- Important symbols: `pvpanic_mmio_probe()`, OF match `"qemu,pvpanic-mmio"`, ACPI ID `"QEMU0001"`.
- Dependencies: `platform_get_mem_or_io()`, `devm_ioport_map()` / `devm_ioremap_resource()`, common `devm_pvpanic_probe()`, `pvpanic_dev_groups`.
- Integration role: resolves the register base from firmware-described resources and hands it to the common pvpanic core.
- Risks: only one resource is expected and must be either IO or MEM; otherwise probe fails.
- Study notes: nice example of dual IORESOURCE_IO / IORESOURCE_MEM support feeding the same core API.
