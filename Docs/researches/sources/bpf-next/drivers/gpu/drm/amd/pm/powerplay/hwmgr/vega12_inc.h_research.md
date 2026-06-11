# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h

Source group: `group-001590-f28fed2328b6`
Grouped report: `Docs/researches/groups/group-001590-f28fed2328b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`
Purpose: thin register-include aggregator for Vega12-specific hardware blocks.

Important symbols/configuration:
- Includes register offset/default/mask headers for `THM`, `MP`, `GC`, and `NBIO` IP blocks.

Dependencies:
- Entirely dependent on generated `asic_reg/...` headers.

Integration role:
- Lets implementation files include one Vega12 umbrella header instead of block-specific register headers.

Risks:
- No guards beyond the header guard; correctness depends on matching ASIC/IP version headers (`thm_9_0`, `gc_9_2_1`, `nbio_6_1`).
- ABI/register mismatch here would propagate widely because thermal, PCIe, and SMU-control code all include it.

Study notes:
- This file is purely compile-time wiring; the interesting behavior is in the register users such as `vega12_thermal.c` and PCIe helpers in `vega12_hwmgr.c`.
