# Research: sources/bpf-next/drivers/watchdog/rti_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rti_wdt.c`
- Purpose/integration: watchdog-core driver for TI K3 RTI watchdog, with runtime PM and optional reserved-memory bootstatus handoff.
- Key symbols/config: preload is `(timeout * freq) >> 13` capped by `WDT_PRELOAD_MAX`; hardware is always windowed, so `min_hw_heartbeat_ms` is derived from open-window size plus `MAX_HW_ERROR`; reserved memory containing sentinel words marks previous watchdog reset.
- Risks/study notes: if hardware is already running, probe reconstructs heartbeat, window size, and last keepalive; no stop op is exposed, effectively nowayout; bootstatus depends on a DT reserved-memory region of at least 12 bytes and is cleared after read.
