# Research: sources/bpf-next/arch/arm/mach-pxa/am300epd.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/am300epd.c`
Purpose: board driver for the AM300 EPD kit using `broadsheetfb`. Key symbols/config: module param `panel_type`, `am300_pin_config`, GPIO control lines plus 16-bit HDB bus, `am300_get_hdb()/set_hdb()`, `am300_set_ctl()`, and `am300_board` callback table. Dependencies/integration: configures many GPIOs through `pxa2xx_mfp_config()`, requests `"broadsheetfb"` as a module, and registers a `platform_device` that passes board callbacks to the generic framebuffer driver. Risks/study notes: GPIO bus naming uses `sprintf(dbname, "DB%d", i)` where `i` is the GPIO number, not bit index; error recovery has two-stage GPIO cleanup and should be read carefully; the wait path is polling/waitqueue based with a TODO about recovery.
