# Research: sources/bpf-next/drivers/i2c/busses/i2c-isch.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-isch.c`
- Purpose: Intel SCH SMBus host driver exposing SMBus transactions through port-mapped registers.
- Important symbols/config: `struct sch_i2c` holds adapter plus mapped SMBus base; `sch_access()` translates Linux SMBus transaction types into controller register programming; `sch_transaction()` starts and polls completion with `read_poll_timeout`.
- Dependencies/integration: platform driver on `"isch_smbus"`, uses `IORESOURCE_IO` plus `devm_ioport_map`, implements only `.smbus_xfer`, and advertises SMBus quick/byte/word/block support.
- Risks/study notes: this is SMBus-only, not generic I2C message transfer; clock divider auto-initialization depends on module param `backbone_speed`; block-length validation is explicit on read and write, so caller-visible failures can come from malformed target responses.
