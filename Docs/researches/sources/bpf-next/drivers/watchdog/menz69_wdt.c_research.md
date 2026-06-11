# Research: sources/bpf-next/drivers/watchdog/menz69_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/menz69_wdt.c`
- Purpose/integration: MCB-bus watchdog driver for the MEN z069 IP core, using memory resources obtained from the MCB framework.
- Key symbols/dependencies: `WTR` carries both enable and timeout count, `WVR` toggles between `0x5555` and `0xaaaa` for keepalive, and timeouts are expressed in 500 Hz ticks.
- Risks/study notes: Probe uses manual `watchdog_register_device()` rather than the devm variant and therefore pairs it with explicit unregister/release in `.remove`; timeout writes preserve the enable bit while replacing the counter field; no bootstatus or restart path is implemented.
