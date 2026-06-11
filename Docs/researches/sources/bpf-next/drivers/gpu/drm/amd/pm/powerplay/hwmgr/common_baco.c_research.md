# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.c

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.c`
- Purpose: shared interpreter for BACO command tables.
- Important symbols/configuration: `baco_wait_register()` polls a masked register value with a 5-second max (`5000 * msleep(1)`), `baco_cmd_handler()` executes `CMD_WRITE`, `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, and delay commands, and `baco_program_registers()` / `soc15_baco_program_registers()` walk command arrays.
- Dependencies: uses `pp_hwmgr`, `amdgpu_device`, and MMIO helpers `RREG32/WREG32`; the SOC15 variant also uses `adev->reg_offset[...]` indirection.
- Integration role: central reusable engine behind all table-based BACO implementations in this subset.
- Risks: `CMD_READMODIFYWRITE` applies `(data & ~mask) | (value << shift)` without re-masking the shifted value, so callers must ensure `value` fits the field. Polling sleeps in 1 ms units, which is simple but coarse for tight hardware timing.
- Study notes: understanding this file makes the per-ASIC BACO files much easier to read; they are data, this file is the executor.
