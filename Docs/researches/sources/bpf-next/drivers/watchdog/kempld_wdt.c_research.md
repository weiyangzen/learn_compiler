# Research: sources/bpf-next/drivers/watchdog/kempld_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/kempld_wdt.c`
- Purpose/integration: Kontron PLD watchdog driver with two-stage semantics mapped into Linux timeout + pretimeout, using the parent MFD (`kempld`) for register access and locking.
- Key symbols/dependencies: Stage registers are discovered dynamically by probing writable bytes; `kempld_wdt_set_stage_action()` and `kempld_wdt_set_stage_timeout()` map Linux operations to PLD stage actions (`RESET`, `NMI`, etc.) and prescaler-based counters.
- Risks/study notes: Hardware semantics differ from Linux API, so the driver translates pretimeout into “first stage duration” and final timeout into “second stage duration”; stage availability depends on writable register masks and feature bits (`KEMPLD_FEATURE_BIT_NMI`); suspend stores current enable state and replays stop/start on resume.
