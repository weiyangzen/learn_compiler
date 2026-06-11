# Research: sources/bpf-next/drivers/input/serio/i8042-jazzio.h

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/i8042-jazzio.h`
Purpose: Jazz platform-specific i8042 backend using `jazz_kh` register block and distinct keyboard/mouse IRQs.  
Important symbols/configuration: `I8042_KBD_IRQ = JAZZ_KEYBOARD_IRQ`, `I8042_AUX_IRQ = JAZZ_MOUSE_IRQ`, direct register accessors, and no reset policy override in init.  
Dependencies/integration: included by `i8042.h` for `CONFIG_MACH_JAZZ`; otherwise just supplies macros/helpers to `i8042.c`.  
Risks/study notes: region reservation is also compiled out; compared with other backends this one is almost pure address/IRQ binding, so the interesting behavior still lives in `i8042.c`.
