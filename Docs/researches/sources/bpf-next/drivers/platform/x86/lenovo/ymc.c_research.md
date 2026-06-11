# Research: sources/bpf-next/drivers/platform/x86/lenovo/ymc.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/ymc.c`
- Purpose: Lenovo Yoga Mode Control driver that reports convertible/tablet posture as `SW_TABLET_MODE`.
- Important symbols: event/query GUIDs, `force` module parameter, DMI chassis whitelist, `lenovo_ymc_keymap`, `lenovo_ymc_notify()`.
- Dependencies/integration: Uses WMI both for event delivery and for querying current state, sparse-keymap for posture code translation, and also notifies the separate `ideapad-laptop` namespace.
- Behavior details: Every notify triggers a query method on a second GUID and reports the returned integer through the sparse keymap; probe also calls notify once to seed initial state.
- Risks: The WMI event payload is ignored and state always comes from a fresh method call. Force-loading bypasses the convertible chassis check. Query return type must be integer or the event is discarded.
- Study notes: The file models posture codes as switch events rather than hotkeys, which is why the sparse keymap entries use `KE_SW`.
