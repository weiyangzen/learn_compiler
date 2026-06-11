# Research: sources/bpf-next/drivers/watchdog/w83627hf_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/w83627hf_wdt.c`
Large Super-I/O watchdog driver covering many Winbond/Nuvoton chips, with DMI quirks for alternate unlock sequences and extensive chip-specific pinmux/setup during init. The key architecture is `wdt_find()` to identify the chip and choose register offsets, `w83627hf_init()` to enable logical device/pins and inspect existing watchdog state, and runtime helpers `wdt_set_time()`, `wdt_start()`, `wdt_stop()`, `wdt_get_time()` which all operate through `superio_enter/select/exit`. Integration is still via watchdog core rather than miscdevice, but hardware control is fully global and singleton; risks include high hardware coupling, broad chip matrix maintenance burden, and possible board-specific pin routing assumptions left to BIOS on newer chips.
