# Research: sources/bpf-next/include/linux/mfd/rsmu.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rsmu.h`
Core interface for Renesas SMU devices, defining max I/O counts, supported device IDs in `enum rsmu_type`, and `struct rsmu_ddata` carrying `dev`, `regmap`, mutex, type, and current page. Integration role is as shared context for I2C/SPI subdevices needing serialized multi-step access. Risk is page-sensitive access: callers must honor `lock` and `page` semantics or register operations can bleed across device pages.
