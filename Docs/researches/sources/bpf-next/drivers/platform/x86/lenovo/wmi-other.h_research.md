# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.h`
- Purpose: Public notifier API for `lenovo-wmi-other`.
- Important symbols: raw and devm notifier registration/unregistration prototypes.
- Dependencies/integration: Used by `wmi-gamezone.c` so Other Mode can ask GameZone for the current thermal mode.
- Risks: The interface is notifier-based rather than a typed function call, so command numbers and payload types are implicit contracts.
- Study notes: Small header, but it carries the cross-driver control path used for “custom mode” gating.
