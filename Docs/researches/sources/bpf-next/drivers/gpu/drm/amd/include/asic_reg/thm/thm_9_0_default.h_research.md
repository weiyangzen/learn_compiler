# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_default.h

Source group: `group-001556-d4d32ba3c602`
Grouped report: `Docs/researches/groups/group-001556-d4d32ba3c602_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_default.h`
Purpose: reset/default register values for the THM block on the `9_0` generation. This is configuration data only: `mm<register>_DEFAULT` constants.

Important symbols/configuration:
- Safety/thermal defaults: `mmTHM_TCON_HTC_DEFAULT 0x00004000`, `mmTHM_TCON_THERM_TRIP_DEFAULT 0x00000001`, interrupt control defaults, die temperature defaults, `mmCG_MULT_THERMAL_CTRL_DEFAULT 0x08400001`.
- GPIO/pad defaults: `mmTHM_GPIO_*_DEFAULT` mostly `0x...f9`, indicating a repeated pad-control template across prochot, thermtrip, PWM, tach, pump, and MACO enable pins.
- Fan/pump control defaults: `mmCG_FDO_CTRL*`, `mmCG_TACH_CTRL`, `mmCG_PUMP_CTRL*`, `mmCG_PUMP_TACH_CTRL`.
- Local/remote sensor defaults: `mmTHM_TCON_LOCAL*`, `mmTHM_TMON*_COEFF`, `mmSBTSI_REMOTE_TEMP_DEFAULT`, `mmSBRMI_*_DEFAULT`, `mmSMBUS_*_DEFAULT`.
- BACO-related defaults: `mmTHM_BACO_*`, `mmSMBUS_BACO_*`.

Dependencies/integration role:
- Pairs naturally with `thm_9_0_offset.h`: offsets tell code where registers live, this header tells what hardware reset state should be or what firmware/programming sequences may assume.
- Useful for initialization code, debug dumps, or validation that hardware/firmware left registers in expected post-reset states.

Risks:
- Defaults are generation-specific; reusing them on another THM IP version can silently misprogram hardware.
- Some defaults encode many fields at once, but this file provides no mask breakdown, so direct editing or review is difficult without a matching field-layout header.
- Large runs of zero defaults for sensor RAM-like windows (`TMON*_RDIL*`, `RDIR*`, remote ranges) should not be mistaken for “unused”; they may simply reset empty.

Study notes:
- The repeated patterns help identify functional clusters: pad control defaults, sensor memory windows, fan/pump controllers, BACO power-management state, and SMBus/RMI transport.
- Comparing these values against runtime dumps would be a practical way to spot firmware- or driver-programmed deviations.
