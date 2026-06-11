## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_offset.h`
Purpose: register address map for the `thm_thm_SmuThmDec` thermal block at base `0x59800`. The file is entirely preprocessor constants: register offsets plus a `*_BASE_IDX` for each register.

Important symbols/configuration:
- Thermal control/status: `regTHM_TCON_CUR_TMP`, `regTHM_TCON_HTC`, `regTHM_TCON_THERM_TRIP`, `regTHM_SW_TEMP`, `regCG_MULT_THERMAL_CTRL`, `regCG_MULT_THERMAL_STATUS`, `regCG_THERMAL_RANGE`.
- Local thermal telemetry/config: `regTHM_TCON_LOCAL2` through `regTHM_TCON_LOCAL15`, `regTHM_DIE1_TEMP`..`regTHM_DIE3_TEMP`, `regTHM_PWRMGT`.
- Sideband/remote management interfaces: `regSMUSBI_*`, `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, `regSMUSBI_ALERT`.
- Every `*_BASE_IDX` is `0` in this header, so callers likely add only the block-relative offset unless another addressing layer exists elsewhere.

Dependencies/integration role:
- Meant to be included by low-level AMD GPU thermal/SMU code that performs MMIO or indirect register access.
- Integrates with bitfield interpretation headers such as the matching `thm_15_0_0_sh_mask.h`; this file alone gives location, not field layout.

Risks:
- No typing or validation; using the wrong ASIC-generation header silently targets the wrong register layout.
- Mixed domains in one block (thermal, SBI, RMI, SMBus) raise the chance of accidental misuse if code assumes all symbols are temperature-only.
- `reg` prefix differs from the `mm` prefix used in older-generation headers, so mechanical cross-version reuse is error-prone.

Study notes:
- Read this together with the mask/shift header to reconstruct full register semantics.
- The grouping shows the block evolved beyond pure thermal sensing into board-management and remote telemetry/control.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_sh_mask.h`
Purpose: bitfield metadata for the same `thm_thm_SmuThmDec` block. Each register gets `__SHIFT` and `__MASK` macros for packing/unpacking 32-bit register values.

Important symbols/configuration:
- Core thermal behavior: `THM_TCON_CUR_TMP__*`, `THM_TCON_HTC__*`, `THM_TCON_THERM_TRIP__*`, `THM_SW_TEMP__SW_TEMP`.
- Multi-sensor aggregation: `CG_MULT_THERMAL_CTRL__TEMP_SEL`, `CG_MULT_THERMAL_STATUS__ASIC_MAX_TEMP`, `CG_THERMAL_RANGE__ASIC_T_MAX/MIN`, `THM_DIE{1,2,3}_TEMP__TEMP/VALID`.
- Local sensor/boot state: `THM_TCON_LOCAL2`..`LOCAL15` expose TMON stagger/init, Tmax/Tmin IDs, TSEN maxima, and `boot_done`.
- Power/clocking: `THM_PWRMGT__CLK_GATE_*`.
- Remote management buses: `SMUSBI_*`, `SBTSI_REMOTE_TEMP__RemoteTcen*`, `SBRMI_*`, `SMBUS_*`, `SMUSBI_SMBUS`, `SMUSBI_ALERT`.

Dependencies/integration role:
- Consumed with the offset header to implement register read/modify/write, field extraction, and default-value interpretation.
- ABI relevance is high: these masks define the hardware contract for thermal limits, prochot signaling, SMBus/RMI packet formatting, and sensor validity bits.

Risks:
- Many fields are status-like but writable-looking by name; misuse can flip hardware control bits instead of just reading telemetry.
- Several packed multi-byte command/data registers (`SBRMI_WRITE_DATA*`, `READ_DATA*`, SMBus block command controls) require correct byte ordering.
- Some fields are labeled `UNUSED` or `Spare`; code should avoid depending on them even though masks exist.
- Temperature encodings are not explained here; consumers must know units/sign/scale from elsewhere.

Study notes:
- The header is most useful as a taxonomy of the block: thermal protection, local/remote sensing, SBI/RMI transport, SMBus controller, and pad control are all present.
- Good first pass is to map each register in the offset header to its field group here, especially `THM_TCON_*`, `THM_DIE*_TEMP`, and `SBRMI/SMBUS` registers.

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
