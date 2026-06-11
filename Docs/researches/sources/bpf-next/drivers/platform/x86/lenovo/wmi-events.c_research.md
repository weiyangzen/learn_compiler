# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.c`
- Purpose: Normalizes Lenovo WMI event GUIDs into a blocking notifier chain for other Lenovo drivers.
- Important symbols: `THERMAL_MODE_EVENT_GUID`, `events_chain_head`, `lwmi_events_register_notifier()`, `devm_lwmi_events_register_notifier()`, `lwmi_events_notify()`.
- Dependencies/integration: Depends on WMI delivery and exports a notifier namespace `LENOVO_WMI_EVENTS`; `wmi-gamezone.c` is an obvious consumer from the visible subset.
- Behavior details: Only `LWMI_EVENT_THERMAL_MODE` is implemented. The notify path accepts only integer payloads, validates known thermal mode enum values, then broadcasts the mode to listeners.
- Risks: Unknown or malformed events are dropped. The notifier result is only checked for `NOTIFY_BAD`; partial-consumer disagreement is otherwise not surfaced.
- Study notes: This file deliberately keeps no policy; it is event fan-out infrastructure.
