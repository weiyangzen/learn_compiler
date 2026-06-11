# Research: sources/bpf-next/drivers/watchdog/gpio_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/gpio_wdt.c`
- Purpose: Generic GPIO-driven watchdog driver for external watchdog chips that either require output toggling or a pulse on a GPIO.
- Key symbols/config: property `hw_algo` (`toggle` or `level`), property `hw_margin_ms`, boolean property `always-running`, module param `nowayout`, `gpio_wdt_disable()` semantics differ by algorithm.
- Dependencies/integration: platform/OF driver with compatible `linux,wdt-gpio`; probe obtains one GPIO descriptor, uses watchdog core with start/stop/ping only, and relies on `max_hw_heartbeat_ms` for software-managed long timeouts.
- Risks/study notes: `always-running` means stop does not disable hardware and leaves `WDOG_HW_RUNNING` set; toggle mode switches the GPIO back to input on disable; invalid `hw_margin_ms` rejects probe, so DT correctness is central.
