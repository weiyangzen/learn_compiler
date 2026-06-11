# Research: sources/bpf-next/drivers/input/touchscreen/goodix_berlin.h

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin.h`
- Purpose: interface header for the separate “Berlin” Goodix family, whose protocol is explicitly distinct from `goodix.c`.
- Important symbols: revision-specific info addresses (`*_ADDR_A`, `*_ADDR_D`), `struct goodix_berlin_ic_data` transport/revision parameters, exported `goodix_berlin_probe()`, PM ops, and sysfs attribute groups.
- Dependencies/integration: consumed by the Berlin core and the I2C/SPI bus frontends; caller supplies `regmap`, IRQ, input ID, and revision data.
- Risks/study notes: transport-specific read prefix/dummy lengths are part of the ABI between SPI transport and core parser.
