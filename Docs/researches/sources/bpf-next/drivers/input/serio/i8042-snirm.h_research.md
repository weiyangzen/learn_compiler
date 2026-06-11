# Research: sources/bpf-next/drivers/input/serio/i8042-snirm.h

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/i8042-snirm.h`
Purpose: SNI RM platform i8042 backend using remapped MMIO plus board-specific IRQ assignments.  
Important symbols/configuration: dynamic `kbd_iobase`, per-board IRQ selection in `i8042_platform_init()`, and readb/writeb register helpers at offsets `0x60/0x64`.  
Dependencies/integration: included by `i8042.h` for `CONFIG_SNI_RM`; used by `i8042.c`.  
Risks/study notes: init maps MMIO but `i8042_platform_exit()` is empty, so the mapping is never explicitly torn down here; RM200 special case is the only visible hardware differentiation.
