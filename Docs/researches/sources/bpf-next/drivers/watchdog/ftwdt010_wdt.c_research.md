# Research: sources/bpf-next/drivers/watchdog/ftwdt010_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/ftwdt010_wdt.c`
- Purpose: Faraday FTWDT010 watchdog driver with optional interrupt “bark” pretimeout and restart support.
- Key symbols/config: register block `WDLOAD/WDRESTART/WDCR`, fixed 5 MHz clock assumption (`WDT_CLOCK`), `ftwdt010_enable()` programs load/restart/control bits, optional IRQ toggles `WDCR_WDINTR`.
- Dependencies/integration: platform MMIO driver with OF match `faraday,ftwdt010` and `cortina,gemini-watchdog`; probe disables bootloader-enabled watchdog before registering, and IRQ presence enables pretimeout notification behavior internally.
- Risks/study notes: timeout math hardcodes 5 MHz rather than reading a clock; interrupt handler only notifies pretimeout and does not clear/ack anything in this file; suspend always clears `WDCR_ENABLE`, resume re-enables only if watchdog core thinks the device is active.
