# Research: sources/bpf-next/drivers/regulator/da9211-regulator.h

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9211-regulator.h`
- Purpose: local register/bit definition header for the DA9211-family dual-buck devices.
- Important symbols: register addresses for status/event/mask/GPIO/BUCK control, page-window settings, `DA9211_SLAVE_SEL`, current-limit masks, per-buck mode fields, and `DA9211_REG_DEVICE_ID`.
- Configuration relevance: encodes the hardware ABI used by the driver for paged register access, dual-buck enable/vsel selection, and event-mask handling.
- Dependencies: none beyond kernel base headers pulled by users.
- Integration role: consumed by `da9211-regulator.c`; the OF-facing mode mapping in the `.c` relies on constants also provided via included external DT bindings.
- Risks/study notes: page selector differs from DA9210 (`SHIFT`/`MASK`), so these headers are not interchangeable; several macros refer to GPIO alternate functions and power-good events currently unused by the visible driver.
