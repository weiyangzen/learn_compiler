# Research: sources/bpf-next/drivers/watchdog/moxart_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/moxart_wdt.c`
- Purpose/integration: MOXART SoC watchdog driver with basic start/stop/set-timeout/restart operations, matched from DT and parameterized by clock rate.
- Key symbols/dependencies: Hardware is minimal: `REG_COUNT`, `REG_MODE`, `REG_ENABLE`; start/restart write `0x5ab9` to mode and `0x03` to enable while loading a count equal to `clock_frequency * timeout`.
- Risks/study notes: Probe defines a local `bool nowayout = WATCHDOG_NOWAYOUT` and there is no module parameter for nowayout in this file, so nowayout is effectively fixed despite the debug print and watchdog-core call; timeout changes only update software state until the next start; there is no ping op, so hardware cannot be refreshed without restart/start semantics.
