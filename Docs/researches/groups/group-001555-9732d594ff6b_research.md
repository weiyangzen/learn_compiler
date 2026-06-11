## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_13_0_2_sh_mask.h`

Purpose: versioned bitfield map for the `thm_thm_SmuThmDec` register block on THM `13.0.2`. It defines `__SHIFT` and `__MASK` macros only, so it is a packing/unpacking contract for MMIO register values rather than executable logic.

Important symbols/configuration:
- Thermal control/status: `THM_TCON_CUR_TMP`, `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, `THM_THERMAL_INT_*`.
- Sensor readout/control: large `THM_TMON0_*` and `THM_TMON1_*` families, `THM_DIE1_TEMP`..`THM_DIE3_TEMP`, `THM_SW_TEMP`, `THM_TMON_CONFIG*`, `THM_TMON*_COEFF`.
- Cooling control: `CG_FDO_CTRL*`, `CG_TACH_*`, `CG_PUMP_CTRL*`, `CG_PUMP_TACH_*`, `CG_*_STATUS`.
- Platform/sideband interfaces: `SBTSI_REMOTE_TEMP`, `SBRMI_*`, `SMBUS_*`, `XTAL_CNTL`, `THM_PWRMGT`, `THM_GPIO_*`, `THM_GPIO_MACO_EN_CTRL`.
- Local aggregation/state: `THM_TCON_LOCAL0`..`THM_TCON_LOCAL15`, including global max/min temperature IDs and per-TMON max tracking.

Dependencies:
- No includes beyond its guard; it is meant to be consumed by companion offset/address headers and generic register helpers.
- Naming strongly couples it to THM `13.0.2`; field names are the ABI.

Integration role:
- Low-level driver code uses these constants to compose register writes and decode hardware readbacks for thermal throttling, trip handling, fan/pump control, sensor telemetry, and SMBus/RMI sideband plumbing.

Risks:
- Extremely repetition-heavy; a wrong version pairing with offsets would silently program wrong bits.
- Reserved fields (`RSVD*`) are exposed; generic code must avoid writing them unless hardware docs require it.
- The file bakes in layout assumptions for many repeated sensor registers, so copy/paste errors in users of these macros are easy.

Study notes:
- `THM_TMON0_RDIL*`/`RDIR*` and `THM_TMON1_RDIL*`/`RDIR*` follow a rigid `{Z, VALID, TEMP}` pattern.
- `THM_TCON_CUR_TMP` in this version has no `REMOTE_TJ_SEL` field.
- `THM_TCON_LOCAL9`..`15` still use `TMON` naming, which is a useful version marker when comparing newer headers.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_offset.h`

Purpose: register offset table for THM `14.0.2`. Unlike the mask headers, this file maps symbolic register names to word offsets within the block, with the block base noted as `0x59800`.

Important symbols/configuration:
- Every register has `regNAME` and `regNAME_BASE_IDX`; all visible `BASE_IDX` values are `0`.
- Thermal/core control region: `regTHM_TCON_*`, `regTHM_SW_TEMP`, `regCG_*`, `regXTAL_CNTL`, `regTHM_PWRMGT`.
- Local thermal state: `regTHM_TCON_LOCAL2`..`regTHM_TCON_LOCAL15`.
- BACO sequencing/control: `regTHM_BACO_CNTL`, `regTHM_BACO_TIMING0/1/2`, `regTHM_BACO_TIMING`.
- Sideband/SMBus/RMI: `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, `regSMBUS_BACO_ADDR_RANGE*`.

Dependencies:
- Intended to pair with the same-version mask header for field extraction/insertion.
- Consumers must add these offsets to the documented base address or block-specific base chosen elsewhere.

Integration role:
- This is the address map used by driver MMIO accessors. It defines which registers exist for this ASIC revision and exposes visible register numbering gaps as part of the hardware layout.

Risks:
- Gaps are significant and likely intentional (`0x002a` to `0x002d`, `0x0164` to `0x0166`, etc.); code must not assume contiguous register ranges.
- The presence of only `LOCAL2`..`LOCAL15` in this map means shared code cannot assume `LOCAL0/1` exist for this revision.
- `BASE_IDX` is uniform here, but callers should not hardcode that assumption if they share infrastructure with other blocks.

Study notes:
- This file is narrower than the older `13.0.2` mask surface: no visible `TMON` per-lane data offsets appear here.
- BACO and SMUSBI/SMBus regions are first-class in this revision and deserve attention when tracing power-state code.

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
