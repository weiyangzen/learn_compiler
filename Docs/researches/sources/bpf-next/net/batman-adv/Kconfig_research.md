# Research: sources/bpf-next/net/batman-adv/Kconfig

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/Kconfig`
- Purpose: build-time configuration surface for the batman-adv mesh subsystem and optional features.
- Important symbols/config: `BATMAN_ADV` main tristate; `BATMAN_ADV_BATMAN_V`, `BATMAN_ADV_BLA`, `BATMAN_ADV_DAT`, `BATMAN_ADV_MCAST`, `BATMAN_ADV_DEBUG`, `BATMAN_ADV_TRACING`.
- Dependencies: feature toggles constrain build composition and depend on kernel subsystems like `INET`, `CFG80211`, `EVENT_TRACING`, `BRIDGE`.
- Integration role: governs which source files in `Makefile` are compiled and what runtime capabilities exist.
- Risks: mixed built-in/module dependency exclusions (`CFG80211=m && BATMAN_ADV=y`, `BRIDGE=m && BATMAN_ADV=y`) matter for legal link combinations; BATMAN_V is explicitly experimental.
- Study notes: use this with `Makefile` to map feature flags to compilation units.
