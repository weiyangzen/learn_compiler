# Research: sources/bpf-next/drivers/watchdog/menf21bmc_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/menf21bmc_wdt.c`
- Purpose/integration: MEN BMC watchdog front-end layered on the parent I2C client, exposing watchdog-core ops through SMBus commands.
- Key symbols/dependencies: BMC commands `WD_ON/OFF/TRIG/TIME/STATE` and reset-reason register `RST_RSN` define the protocol; timeout is stored in 100 ms units in firmware, so `.set_timeout` multiplies seconds by 10.
- Risks/study notes: Probe reads existing BMC timeout first because firmware persists it across system restarts; shutdown forces watchdog off via SMBus regardless of nowayout policy visible here; bootstatus mapping is limited to a few hardcoded reason codes.
