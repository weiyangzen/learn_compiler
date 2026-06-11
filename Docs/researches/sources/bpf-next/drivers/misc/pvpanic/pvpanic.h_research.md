# Research: sources/bpf-next/drivers/misc/pvpanic/pvpanic.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic.h`
- Purpose: tiny internal header for the pvpanic core API.
- Important symbols: `devm_pvpanic_probe()`, `pvpanic_dev_groups`.
- Dependencies: `struct device`, attribute-group forward declarations.
- Integration role: contract between common core and PCI/MMIO frontends.
- Risks: none.
- Study notes: deliberately minimal to keep transports thin.
