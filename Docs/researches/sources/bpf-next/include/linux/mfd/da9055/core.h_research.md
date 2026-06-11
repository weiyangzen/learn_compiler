# Research: sources/bpf-next/include/linux/mfd/da9055/core.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da9055/core.h`
- Purpose: DA9055 core MFD header with shared device struct, small IRQ ID set, regmap helpers, and lifecycle API.
- Important symbols: named PMIC IRQ constants (`DA9055_IRQ_*`), `struct da9055`, inline register/group access helpers, `da9055_device_init()`, `device_exit()`, and exported `da9055_regmap_config`.
- Dependencies/integration: depends on interrupts and regmap; this header is the common bridge between transport code and DA9055 child drivers.
- Risks: IRQ constants are sparse/non-sequential (`NONKEY` is `0x00`, `ALARM` is `0x01`, `REGULATOR` is `0x0B`), so callers must treat them as logical sources, not array indices unless mapping code guarantees that. Group write uses `regmap_raw_write`, unlike the read side’s `regmap_bulk_read`, so bus formatting assumptions matter.
- Study notes: compare with DA9052: DA9055 is structurally similar but leans more heavily on regmap and exposes a smaller public surface.
