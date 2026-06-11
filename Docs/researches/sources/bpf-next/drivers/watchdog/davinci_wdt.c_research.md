# Research: sources/bpf-next/drivers/watchdog/davinci_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/davinci_wdt.c`
- Purpose: TI DaVinci/Keystone watchdog driver programming a 64-bit timer/watchdog block directly.
- Key symbols/config: `DEFAULT_HEARTBEAT`, `MAX_HEARTBEAT`, register set `TIM12/TIM34/PRD12/PRD34/TCR/TGCR/WDTCR`, two-key service/start sequences `WDKEY_SEQ0/SEQ1`.
- Dependencies/integration: needs MMIO resource and enabled clock; watchdog ops include `restart` and `get_timeleft`; driver forces `nowayout` via `watchdog_set_nowayout(wdd, 1)`.
- Risks/study notes: `.stop` is wired to `davinci_wdt_ping`, so “stop” only services the watchdog because hardware cannot really be stopped once active; timeout programming writes 64-bit period split across 32-bit registers; no explicit suspend/resume support is present.
