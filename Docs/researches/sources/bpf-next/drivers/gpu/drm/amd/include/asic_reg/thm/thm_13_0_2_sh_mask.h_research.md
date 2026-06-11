# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_13_0_2_sh_mask.h

Source group: `group-001555-9732d594ff6b`
Grouped report: `Docs/researches/groups/group-001555-9732d594ff6b_research.md`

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
