# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux.c`
Purpose: generic auxiliary-device discovery bus layered on top of an `i2c_adapter`. Important symbols: `via_aux_probe()` allocates `struct via_aux_bus`, initializes driver list, and runs all known probe routines; `via_aux_free()` tears down detected aux drivers; `via_aux_get_preferred_mode()` queries attached drivers for a preferred display mode. Dependencies/integration: used by `viafbdev.c` to probe display-side I2C buses and derive default modes from EDID or external transmitter presence. Risks/study notes: `get_preferred_mode()` keeps the last non-NULL answer from the list, so probe order defines precedence.
