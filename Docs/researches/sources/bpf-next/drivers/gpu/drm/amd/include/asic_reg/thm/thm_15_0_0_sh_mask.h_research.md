# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/thm/thm_15_0_0_sh_mask.h

Source group: `group-001556-d4d32ba3c602`
Grouped report: `Docs/researches/groups/group-001556-d4d32ba3c602_research.md`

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
