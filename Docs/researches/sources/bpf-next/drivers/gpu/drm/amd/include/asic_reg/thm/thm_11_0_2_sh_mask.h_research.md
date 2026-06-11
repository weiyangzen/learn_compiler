# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_sh_mask.h

Source group: `group-001554-be12fef1b7ed`
Grouped report: `Docs/researches/groups/group-001554-be12fef1b7ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_sh_mask.h`
Purpose: bitfield definitions for the limited THM/fan register subset used by THM version `11_0_2`.

Important symbols/configuration:
- Aggregate temp: `CG_MULT_THERMAL_STATUS__ASIC_MAX_TEMP`, `__CTF_TEMP`.
- Fan control: `CG_FDO_CTRL0__FDO_STATIC_DUTY`, `CG_FDO_CTRL1__FMAX_DUTY100`, `CG_FDO_CTRL2__TMIN` and `__FDO_PWM_MODE`.
- Tach input: `CG_TACH_CTRL__TARGET_PERIOD`.
- Thermal interrupts: full field set for `THM_THERMAL_INT_ENA` and `THM_THERMAL_INT_CTRL`.
- Thermal trip: full field set for `THM_TCON_THERM_TRIP`.
- Fan duty status: `CG_THERMAL_STATUS__FDO_PWM_DUTY`.

Dependencies:
- Meant to pair directly with `thm_11_0_2_offset.h`.
- Consumers still need register read/write helpers and any temperature/fan policy logic from other source files.

Integration role:
- Encodes the exact hardware contract for interrupt thresholds, trip control, PWM duty programming, and tachometer timing on this THM revision.
- Compared with `10_0`, this exposed subset is much smaller and focused on runtime thermal/fan operations.

Risks:
- Partial coverage: only some registers in the `11_0_2` offset file have matching field macros here.
- Similar field names across generations may hide subtle layout changes; only exact header pairing is safe.

Study notes:
- `THM_THERMAL_INT_*` and `THM_TCON_THERM_TRIP` layouts match the `10_0` header in the visible definitions, suggesting some cross-generation register stability.
- `CG_*` fan-control fields are concise enough that policy code likely writes complete bytes/bitfields rather than many scattered flags.
