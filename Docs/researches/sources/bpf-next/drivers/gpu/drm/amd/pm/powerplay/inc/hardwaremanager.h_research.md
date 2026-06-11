# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/hardwaremanager.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/hardwaremanager.h`
Purpose: generic PowerPlay hardware-manager contract. It defines platform capabilities, descriptor/state structs, helper macros, and the exported generic PHM function surface.

Important symbols/configuration:
- `enum phm_platform_caps` is the master capability bitmap namespace; Vega20 code sets many of these via `phm_cap_set/unset`.
- `struct phm_platform_descriptor` holds OD, TDP, clock-step, and hardware-level capability metadata used across policy code.
- `PP_CAP(c)` wraps capability checks against `hwmgr->platform_descriptor.platformCaps`.
- `struct phm_fan_speed_info`, `PP_Clocks`, `phm_odn_clock_levels`, `PHM_PerformanceLevel`, and clock info structs form generic data contracts.
- Inline helpers `phm_cap_set`, `phm_cap_unset`, `phm_cap_enabled` implement capability bitfield mutation.

Dependencies:
- Forward declares `pp_hwmgr`, display and power-state types, then exports generic helper APIs.

Integration role:
- Core abstraction layer that `vega20_hwmgr.c` plugs into.
- Vega20-specific code depends on this header for capability toggles, descriptor fields, and callback expectations.

Risks:
- Capability bitmap is large and shared across many ASIC generations; setting the wrong cap changes generic upper-layer behavior.
- Many structs are generic overlays used by multiple backends, so fields may be sparsely meaningful per ASIC.

Study notes:
- For Vega20 research, focus on `phm_platform_caps`, `phm_platform_descriptor`, `PP_CAP`, and the generic clock/fan structs; those are the main touchpoints in the visible implementation.
