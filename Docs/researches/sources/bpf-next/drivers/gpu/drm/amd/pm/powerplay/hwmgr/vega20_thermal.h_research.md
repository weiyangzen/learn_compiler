# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_thermal.h`
Purpose: thermal/fan API declarations and small constants for Vega20.

Important symbols/configuration:
- `struct vega20_temperature` names the thermal domains the ASIC/firmware may expose.
- Constants define alert masks, valid thermal ranges, and static fan PWM modes.
- Declares the public thermal/fan entry points used by the hardware-manager callback table.

Dependencies:
- Includes `hwmgr.h`.

Integration role:
- Shared header between `vega20_hwmgr.c` and `vega20_thermal.c` for callback binding and direct calls.

Risks:
- `struct vega20_temperature` is defined but not visibly used in this subset.

Study notes:
- The header shows the exported surface area; actual implementation only covers part of the named thermal domains directly.
