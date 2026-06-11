# Research: sources/bpf-next/drivers/input/touchscreen/goodix_berlin_core.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_core.c`
- Purpose: core runtime for Goodix Berlin controllers; powers device, validates firmware/IC info, configures MT input, handles IRQ event parsing, and exposes raw register sysfs access.
- Important symbols: checksum validation helpers; packed firmware/IC-info structs; `goodix_berlin_core`; event flow through `goodix_berlin_irq()` and `goodix_berlin_touch_handler()`; `goodix_berlin_parse_ic_info()` extracts only runtime-needed `touch_data_addr`.
- Dependencies/integration: transport-agnostic via `regmap`; used by I2C and SPI wrappers; depends on regulators, optional reset GPIO, MT input subsystem, and exported PM ops plus `registers` binary sysfs attribute group.
- Risks/study notes: comments document the nontrivial partial-read layout for 1/2/>2 contacts; stylus event types are detected but ignored with warnings; raw sysfs register R/W is powerful and minimally filtered; missing features are listed in-file and are real functional gaps.
