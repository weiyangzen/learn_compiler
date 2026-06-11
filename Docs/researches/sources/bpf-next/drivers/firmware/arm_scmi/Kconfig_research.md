# Research: sources/bpf-next/drivers/firmware/arm_scmi/Kconfig

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/Kconfig`
- Purpose: Kconfig menu for ARM SCMI core, transports, quirks, raw mode, debug counters, vendor subtrees, and SCMI system power control.
- Important symbols/config: `ARM_SCMI_PROTOCOL`; debug/behavior toggles `ARM_SCMI_RAW_MODE_SUPPORT`, `..._COEX`, `ARM_SCMI_DEBUG_COUNTERS`, `ARM_SCMI_QUIRKS`; separate `ARM_SCMI_POWER_CONTROL`.
- Dependencies/integration: controls the protocol bus/core built by `arm_scmi/Makefile`, transport submenus, and whether raw mode suppresses normal device requests.
- Risks: raw mode materially changes bus behavior; `COEX` setting explicitly trades correctness of testing against coexistence with normal stack.
- Study notes: this menu explains several runtime branches visible later in `bus.c` and `common.h`, especially raw-mode rejection of requested devices and optional debug counter codepaths.
