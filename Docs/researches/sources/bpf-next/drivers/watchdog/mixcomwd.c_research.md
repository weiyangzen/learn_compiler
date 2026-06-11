# Research: sources/bpf-next/drivers/watchdog/mixcomwd.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/mixcomwd.c`
- Purpose/integration: Legacy ISA-style watchdog driver for MixCom/FlashCOM cards, exposing `/dev/watchdog` via miscdevice and using an internal kernel timer because hardware cannot be stopped.
- Key symbols/dependencies: Card discovery probes a fixed I/O-port list with expected IDs; `mixcomwd_ping()` writes `55` to the watchdog port, and close behavior may arm `mixcomwd_timer` to keep feeding in-kernel every 5 seconds.
- Risks/study notes: Unexpected close leaves hardware running and warns loudly; status reporting mixes “device open” and “internal timer alive” into a simple bitmask; there is no watchdog-core registration or timeout configurability visible here.
