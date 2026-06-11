# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_offset.h

Source group: `group-001556-d4d32ba3c602`
Grouped report: `Docs/researches/groups/group-001556-d4d32ba3c602_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_offset.h`
Purpose: full offset map for the `9_0` THM block at base `0x59800`. It exposes register locations for thermal sensing, interrupts, fan/pump control, BACO, and remote-monitoring interfaces.

Important symbols/configuration:
- Front-end thermal control: `mmTHM_TCON_CUR_TMP`, `mmTHM_TCON_HTC`, `mmTHM_TCON_THERM_TRIP`, `mmTHM_THERMAL_INT_*`.
- Extensive TMON windows: `mmTHM_TMON0_*` and `mmTHM_TMON1_*` local/remote data arrays, plus remote ranges `mmTHM_TMON{0..3}_REMOTE_START/END`.
- Thermal telemetry and control peripherals: `mmTHM_DIE1_TEMP`..`DIE3_TEMP`, `mmCG_MULT_THERMAL_*`, `mmCG_FDO_*`, `mmCG_TACH_*`, `mmCG_PUMP_*`.
- Local config and BACO: `mmTHM_TCON_LOCAL0`..`LOCAL13`, `mmTHM_BACO_*`, `mmXTAL_CNTL`.
- Remote-management transport: `mmSBTSI_REMOTE_TEMP`, `mmSBRMI_*`, `mmSMBUS_*`, `mmSMBUS_BACO_ADDR_RANGE*`.

Dependencies/integration role:
- Core hardware-address contract for THM 9.0 code. Driver code can calculate MMIO addresses as block base plus these offsets.
- Complements `thm_9_0_default.h`; together they support bring-up, reset verification, and low-level thermal/board-management programming.

Risks:
- Much denser and broader than the 15.0.0 subset shown here; there are many adjacent array-like registers where off-by-one errors would be easy.
- `mm`-prefixed naming and the presence of many remote window registers suggest callers must distinguish scalar registers from data-window ranges carefully.
- Again, all `*_BASE_IDX` values are `0`, so any higher-level bank/instance logic must live elsewhere.

Study notes:
- This header reveals THM 9.0 as a larger block than the visible 15.0.0 offset subset, especially around TMON and GPIO/fan/pump infrastructure.
- For understanding runtime behavior, the most valuable clusters are the TMON windows, interrupt registers, fan/pump control registers, and SMBus/RMI interface registers.
