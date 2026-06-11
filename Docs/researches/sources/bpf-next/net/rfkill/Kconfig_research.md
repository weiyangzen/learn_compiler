# Research: sources/bpf-next/net/rfkill/Kconfig

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rfkill/Kconfig`
- Purpose: Kconfig surface for the RFKill subsystem and optional input/GPIO/LED integration.
- Important symbols/configuration: `RFKILL` main tristate; `RFKILL_LEDS` auto-enabled when LED triggers are available; `RFKILL_INPUT` default-on except expert builds; `RFKILL_GPIO` optional generic GPIO-backed driver.
- Dependencies: `LEDS_TRIGGERS`, `INPUT`, `GPIOLIB`, and `COMPILE_TEST`.
- Integration role: controls which source files in `net/rfkill` build and which runtime features in `core.c` are compiled in.
- Risks: LED/input booleans are tightly coupled to compile-time `#ifdef`s in `core.c` and `input.c`.
- Study notes: `RFKILL_INPUT` is a bool, not tristate, so input support is baked into `rfkill` when enabled.
