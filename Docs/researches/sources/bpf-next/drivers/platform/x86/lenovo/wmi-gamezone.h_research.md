# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.h`
- Purpose: Shared enums for GameZone interactions.
- Important symbols: `LWMI_GZ_GET_THERMAL_MODE` notifier command and `enum thermal_mode` values, including `EXTREME=0xE0` and `CUSTOM=0xFF`.
- Dependencies/integration: Used by both `wmi-gamezone.c` and `wmi-other.c`, and indirectly by the event path.
- Risks: These numeric values are firmware-facing and must stay stable across cooperating drivers.
- Study notes: `CUSTOM` mode is central because `wmi-other.c` only permits writes while the platform is in custom mode.
