# Research: sources/bpf-next/drivers/hwmon/adt7x10.h

Source group: `group-001879-9d3833d69914`
Grouped report: `Docs/researches/groups/group-001879-9d3833d69914_research.md`

## `sources/bpf-next/drivers/hwmon/adt7x10.h`
- Purpose: shared header defining logical register numbers, the common probe entry point, and exported PM ops for the ADT7x10 family.
- Important symbols/configuration: register IDs (`ADT7X10_TEMPERATURE` through `ADT7X10_ID`) are logical indices used by both front-ends and the shared core, not necessarily raw bus register numbers for every transport.
- Dependencies/integration: included by `adt7310.c`, `adt7410.c`, and `adt7x10.c`; `adt7x10_probe()` takes a `struct regmap *`, binding the front-ends to the common regmap-based core.
- Risks: the header uses `struct regmap *` without declaring `struct regmap` locally, so it relies on include order in users including `<linux/regmap.h>` first.
- Study notes: small header, but the logical register numbering contract is critical because `adt7310.c` remaps it through `adt7310_reg_table[]` while `adt7410.c` uses the values directly.
