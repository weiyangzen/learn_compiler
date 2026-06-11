# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.h`
- Purpose: Public header for the Lenovo events notifier API.
- Important symbols: `enum lwmi_events_type` currently only defines `LWMI_EVENT_THERMAL_MODE`; prototypes for raw and devm notifier registration.
- Dependencies/integration: Lightweight contract between the event source driver and consumers.
- Risks: Minimal surface area now, but enum values become a cross-module ABI once exported.
- Study notes: The header is intentionally sparse; semantics live in `wmi-events.c`.
