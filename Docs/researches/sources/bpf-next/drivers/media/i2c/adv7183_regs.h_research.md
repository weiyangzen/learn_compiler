# Research: sources/bpf-next/drivers/media/i2c/adv7183_regs.h

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv7183_regs.h`
- Purpose: pure register-definition header for ADV7183, covering control/status registers, VBI-related offsets, saturation/offset registers, timing controls, and other analog decoder configuration points.
- Important symbols/configuration: the file gives the numeric ABI between driver code and hardware, e.g. `ADV7183_IN_CTRL`, `ADV7183_STATUS_1`, `ADV7183_SD_SATURATION_CB/CR`, timing registers, and control blocks used heavily by `adv7183.c`.
- Dependencies/integration: included only as a local hardware map; no logic beyond preprocessor constants and include guard.
- Risks/study notes: this header contains raw addresses only, so behavioral meaning stays in the driver; study it alongside `adv7183_init_regs[]`, `adv7183_log_status()`, and control handlers to understand which parts of the register map are actively exercised.
