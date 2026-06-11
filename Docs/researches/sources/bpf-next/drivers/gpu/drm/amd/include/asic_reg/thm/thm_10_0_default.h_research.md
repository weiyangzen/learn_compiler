# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_default.h

Source group: `group-001553-b4c7c7e279a5`
Grouped report: `Docs/researches/groups/group-001553-b4c7c7e279a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_default.h`
- Purpose: default/reset-value header for THM 10.0 registers. It captures the expected power-on or reference configuration values for thermal, SMBus, and sideband registers.
- Important symbols/configuration:
  - Core thermal control defaults: `mmTHM_TCON_CUR_TMP_DEFAULT`, `mmTHM_TCON_HTC_DEFAULT`, `mmTHM_TCON_THERM_TRIP_DEFAULT`, `mmTHM_THERMAL_INT_*_DEFAULT`.
  - Temperature monitor defaults: `mmTHM_TMON0_*_DEFAULT`, `mmTHM_TMON_CONFIG_DEFAULT`, `mmTHM_TMON_CONFIG2_DEFAULT`, `mmTHM_TMON0_COEFF_DEFAULT`.
  - Local thermal controller defaults: `mmTHM_TCON_LOCAL0..13_DEFAULT`.
  - Sideband/SMBus/SBRMI defaults: `mmSMUSBI_*_DEFAULT`, `mmSBTSI_REMOTE_TEMP_DEFAULT`, `mmSBRMI_*_DEFAULT`, `mmSMBUS_*_DEFAULT`.
  - Remote monitor ranges: `mmTHM_TMON[0-3]_REMOTE_{START,END}_DEFAULT`.
- Dependencies: pairs naturally with THM offset and mask headers; default values are typically used in init code, validation, or register programming tables.
- Integration role: static configuration baseline for THM/SMBus-related bring-up. It defines what “known good” or “reset” means for this ASIC family from software’s perspective.
- Risks:
  - These constants are not self-describing beyond names; using them blindly without field-level context can hide important mode bits.
  - Defaults can be hardware-revision sensitive; transplanting them across ASIC generations would be unsafe.
  - Some nonzero defaults are operationally significant, especially interrupt control, thermal config, SMBus timing, and Prochot behavior.
- Study notes:
  - Most `*_DATA_DEFAULT` registers are zero, so the interesting values are concentrated in control/timing/config registers.
  - `mmTHM_TMON_CONFIG_DEFAULT`, `mmTHM_TMON_CONFIG2_DEFAULT`, `mmSMBUS_TIMING_CNTL*`, and `mmCG_MULT_THERMAL_CTRL_DEFAULT` are good anchors for understanding the intended initial thermal subsystem behavior.
