# Research: sources/bpf-next/drivers/watchdog/machzwd.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/machzwd.c`
- Purpose/integration: Legacy ZF-Logic watchdog driver for MachZ boards, exposing a miscdevice and using an internal software timer to service the short hardware watchdog until userspace stops pinging.
- Key symbols/dependencies: Two-stage hardware (`WD1`, `WD2`) is controlled through indexed I/O ports (`CONTROL`, `COUNTER_1`, `COUNTER_2`, `PULSE_LEN`); `zf_ping()` toggles `RESET_WD1` periodically while `next_heartbeat` tracks user activity.
- Risks/study notes: Action selection is configured through the `action` module parameter and translated by shifting `zf_action`; driver assumes no reliable hardware disable path and relies on timer-mediated servicing; all access is global and port-based, with no watchdog-core registration.
