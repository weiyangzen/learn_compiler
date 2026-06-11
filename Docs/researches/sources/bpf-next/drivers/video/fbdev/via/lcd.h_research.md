# Research: sources/bpf-next/drivers/video/fbdev/via/lcd.h

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/lcd.h`
Purpose: LCD/LVDS declarations and panel-ID constants for the LCD subsystem. Important symbols: VT1631/VT3271 ID registers, named `LCD_PANEL_ID*` constants, and prototypes for LVDS enable/disable, mode set, identification, and mobile-state query. Dependencies/integration: included by higher-level driver code and LVDS helpers; bridges panel naming to logic in `lcd.c` and `via_utility.c`. Risks/study notes: panel-ID naming does not exactly mirror every mapping case in `fp_id_to_vindex()`, so studying both files together is necessary.
