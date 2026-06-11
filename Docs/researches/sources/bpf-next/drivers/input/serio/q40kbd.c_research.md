# Research: sources/bpf-next/drivers/input/serio/q40kbd.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/q40kbd.c`
Purpose: Q40/m68k PS/2 keyboard controller driver exposing a single serio keyboard port.  
Important symbols/configuration: `q40kbd_interrupt()` reads `KEYCODE_REG` when keyboard IRQ bit is set and always unlocks keyboard afterward; `q40kbd_open()` enables hardware IRQ after flushing stale bytes; `q40kbd_stop()` disables IRQs.  
Dependencies/integration: platform driver on Q40 hardware registers and one fixed IRQ; serio port is `SERIO_8042`.  
Risks/study notes: no write method, so this is input-only; locking scope is narrow and hardware-specific register sequencing is central; remove path depends on serio unregister invoking close before IRQ is freed.
