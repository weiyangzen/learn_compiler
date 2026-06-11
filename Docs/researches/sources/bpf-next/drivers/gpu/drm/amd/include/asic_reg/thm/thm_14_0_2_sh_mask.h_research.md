# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_sh_mask.h

Source group: `group-001555-9732d594ff6b`
Grouped report: `Docs/researches/groups/group-001555-9732d594ff6b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_sh_mask.h`

Purpose: THM `14.0.2` bitfield definitions for the same register families named in the offset header. It is the version-specific field layout contract for register programming and decode.

Important symbols/configuration:
- Thermal control remains central: `THM_TCON_CUR_TMP`, `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, `THM_THERMAL_INT_*`, `THM_SW_TEMP`, `CG_MULT_THERMAL_*`, `CG_THERMAL_RANGE`.
- Cooling control persists via `CG_FDO_*`, `CG_TACH_*`, `CG_PUMP_*`.
- Local state changed names: `THM_TCON_LOCAL9`..`15` now use `TSEN` identifiers rather than `TMON`.
- New/expanded control surfaces: `THM_BACO_*`, `SMUSBI_*`, `SMUSBI_SMBUS`, `SMUSBI_ALERT`, `SMBUS_BACO_*`.
- Version deltas visible in fields: `THM_TCON_CUR_TMP` adds `REMOTE_TJ_SEL`; `THM_TCON_LOCAL2` adds `use_tsen_for_temp_sel` and `use_tro_for_temp_sel`; `THM_PWRMGT` adds `DBG_CLK_GATE_EN`.

Dependencies:
- Consumed alongside `thm_14_0_2_offset.h`.
- Like the older header, it assumes external helpers will apply masks/shifts and perform MMIO access.

Integration role:
- Encodes the THM `14.0.2` programming ABI for throttling, fan/pump control, BACO entry/exit timing, and SBI/SMBus/RMI sideband control.

Risks:
- Mixing these masks with `13.0.2` offsets or logic is unsafe because fields and naming changed.
- The file is not a superset of the older header: many `TMON*` data/coeff/config registers are absent from the visible content, so shared code must tolerate version-specific surface area.
- `HM_MAX_HOLD_TEMP_SHADOW_REG_ADDR__*` appears inline after `THM_PWRMGT` without a matching visible offset definition here; that odd placement is a good place to verify surrounding generator output before relying on it.

Study notes:
- BACO support is much more explicit here than in the `13.0.2` header shown.
- `TSEN` renaming and new temperature-selection bits suggest a changed sensor routing model in this revision.
- The repeated `SMUSBI_*`, `SBRMI_*`, and `SMBUS_*` definitions indicate THM now also fronts several management-side sideband interfaces, not just raw temperature/fan registers.
