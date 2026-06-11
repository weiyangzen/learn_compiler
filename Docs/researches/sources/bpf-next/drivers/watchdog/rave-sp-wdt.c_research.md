# Research: sources/bpf-next/drivers/watchdog/rave-sp-wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rave-sp-wdt.c`
- Purpose/integration: platform watchdog driver for Zodiac RAVE SP MCU, layered on parent `struct rave_sp` MFD transport via `rave_sp_exec()`. Registers as a watchdog core device and a reboot notifier because restart cannot be issued from atomic restart context over UART.
- Key symbols/config: `struct rave_sp_wdt_variant` abstracts protocol differences (`legacy` vs `rdu`) for timeout encoding and reset command shape; DT compatibles `zii,rave-sp-watchdog-legacy` and `zii,rave-sp-watchdog`; optional `nvmem` cell `"wdt-timeout"` seeds timeout; `watchdog_set_restart_priority(..., 255)`.
- Risks/study notes: probe unconditionally starts the watchdog and depends on core keepalives; stop path only reconfigures device and does not clear `WDOG_HW_RUNNING`; restart path is split between reboot notifier and watchdog `restart` callback, so reasoning about reset timing needs both functions.
