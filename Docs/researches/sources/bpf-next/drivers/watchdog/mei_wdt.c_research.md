# Research: sources/bpf-next/drivers/watchdog/mei_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/mei_wdt.c`
- Purpose/integration: Intel MEI/iAMT watchdog client driver with a firmware-managed state machine, dynamic registration/unregistration, and optional debugfs state visibility.
- Key symbols/dependencies: Management Control messages are packed in `mei_wdt_start_request/response` and `mei_wdt_stop_request`, sent over `mei_cldev_send()/recv()`; internal states (`PROBE`, `START`, `RUNNING`, `NOT_REQUIRED`, etc.) gate watchdog-core ops and async RX handling.
- Risks/study notes: Registration is deferred until probe-time ping/response establishes whether firmware requires the watchdog; the global `wd_info.firmware_version` is mutated at probe, so it is shared across device instances; unregister-on-firmware-not-required is offloaded to a worker to avoid watchdog-core lock inversion.
