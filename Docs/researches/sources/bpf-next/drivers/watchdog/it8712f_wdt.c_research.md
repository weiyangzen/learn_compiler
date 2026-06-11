# Research: sources/bpf-next/drivers/watchdog/it8712f_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/it8712f_wdt.c`
- Purpose/integration: Legacy miscdevice watchdog for the IT8712F Super-I/O, using the game-port base as a “Dog Food” reset source and explicit Super-I/O configuration cycles.
- Key symbols/dependencies: `superio_enter/exit/select`, `WDT_CONTROL/WDT_CONFIG/WDT_TIMEOUT`, `wdt_control_reg`, and `margin` drive configuration; revision detection changes timeout width from 8 to 16 bits.
- Risks/study notes: Driver depends on muxed access to the global Super-I/O config ports `0x2e/0x2f`; keepalive can be indirect via game-port reads (`WDT_RESET_GAME`); it uses the old miscdevice ioctl path and “magic close” handling instead of watchdog-core registration.
