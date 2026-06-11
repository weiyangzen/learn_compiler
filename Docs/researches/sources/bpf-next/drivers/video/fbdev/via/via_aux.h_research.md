# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux.h`
Purpose: shared abstraction for tiny I2C-attached aux “drivers” inside the fbdev stack. Important symbols: `struct via_aux_bus`, `struct via_aux_drv`, helpers `via_aux_add()` and `via_aux_read()`, plus per-device probe declarations. Dependencies/integration: all `via_aux_*` probe files use this to register themselves onto a bus list. Risks/study notes: `via_aux_add()` copies the passed stack `drv` by value into heap memory, so callbacks/data pointers must already reference durable storage; `cleanup()` only frees `drv->data`, while the wrapper frees the copied struct itself.
