# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_inc.h

Source group: `group-001591-1b184c170978`
Grouped report: `Docs/researches/groups/group-001591-1b184c170978_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_inc.h`
Purpose: thin include aggregator for Vega20 register definitions.

Important symbols/configuration:
- Includes THM 11.0.2, MP 9.0, and NBIO 7.4 offset/mask headers.

Dependencies:
- No logic; purely depends on generated `asic_reg/...` headers.

Integration role:
- Centralizes register-header selection so source files can use `RREG32_SOC15`, field masks, and register names without repeating ASIC header lists.

Risks:
- Very version-specific; wrong register generation would silently break direct register access in thermal/fan/PCIe paths.

Study notes:
- Useful as a hint of which IP blocks this subset programs directly: thermal controller, MP/SMU-related registers, NBIO/PCIe.
