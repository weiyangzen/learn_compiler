# Research: sources/bpf-next/drivers/input/touchscreen/hideep.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/hideep.c`
- Purpose: HiDeep I2C touchscreen driver with normal runtime input handling plus substantial in-field firmware/NVM programming support exposed through sysfs.
- Important symbols: `hideep_ts` aggregates regmap, power, reset, mutex, DWZ metadata, and a shared aligned transfer buffer; programming path includes `hideep_enter_pgm()`, NVM unlock/program/verify helpers, `hideep_load_dwz()`, and `hideep_update_firmware()`; runtime input path is `hideep_irq()` plus `hideep_parse_and_report()`.
- Dependencies/integration: relies on 16-bit little-endian regmap, regulators `vdd`/`vid`, optional reset GPIO, IRQ, sysfs attrs (`version`, `product_id`, `update_fw`), ACPI/OF matching, and a kernel-internal property to force native protocol mode.
- Risks/study notes: firmware update is invasive and hardware-specific, including raw peripheral-register access in program mode; `xfer_buf` is reused across unrelated protocols and depends on alignment comments being true; sysfs-triggered flashing is serialized with `dev_mutex` and IRQ disable, but remains the highest-risk path.
