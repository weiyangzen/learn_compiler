# Research: sources/bpf-next/drivers/input/joystick/amijoy.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/amijoy.c`
- Purpose: Amiga-specific joystick driver reading joystick registers and a button bit from Amiga custom hardware on vertical blank IRQ.
- Important symbols/config: module param `map` (`amijoy[2]`) selects enabled ports; `amijoy_interrupt()` translates raw hardware bits into `ABS_X`, `ABS_Y`, and a trigger button.
- Dependencies/integration: depends on `asm/amigahw.h`, `asm/amigaints.h`, `IRQ_AMIGA_VERTB`, and direct `request_mem_region()` over Denise register addresses. Devices register as `BUS_AMIGA`.
- Risks/study notes: advertised key bits are `BTN_LEFT/BTN_MIDDLE/BTN_RIGHT`, but reporting uses `BTN_TRIGGER`; that mismatch is notable. IRQ lifetime is reference-counted with `amijoy_used`; init/exit also manage MMIO reservation manually.
