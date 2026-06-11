# Research: sources/bpf-next/include/uapi/linux/atm_idt77105.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atm_idt77105.h`
- Purpose: IDT77105 PHY driver-specific stats ioctls.
- Important symbols/configuration: `struct idt77105_stats`; `IDT77105_GETSTAT` and `GETSTATZ`.
- Dependencies/integration: layered on ATM PHY private ioctl space and `atmif_sioc`.
- Risks: stats retrieval shape is stable, but the meaning/cadence of counters is PHY-specific.
- Study notes: `GETSTATZ` follows the common “read and zero” pattern.
