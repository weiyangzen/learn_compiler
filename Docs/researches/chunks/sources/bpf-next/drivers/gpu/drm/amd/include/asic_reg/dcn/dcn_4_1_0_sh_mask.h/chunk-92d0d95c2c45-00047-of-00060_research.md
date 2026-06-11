## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields, for DisplayPort/USB-C PHY-related `DPCSSYS_CR2_*` blocks. The visible section starts mid-definition, so the first `NE3_DIG_RX_STAT_STAT_CTL0__RESERVED_0_MASK` line is incomplete relative to the surrounding naming pattern.

Important symbol groups:

- `DPCSSYS_CR2_LANE3_DIG_RX_STAT_*`: lane 3 receive-stat/control fields, including statistic counter enables, sample counters, pattern match controls, delay controls, stop controls, and status counters.
- `DPCSSYS_CR2_LANE3_DIG_ANA_TX_*` and `DPCSSYS_CR2_LANE3_ANA_TX_*`: lane 3 analog TX override, equalization, termination, DCC calibration, VREG, ATB measurement, power, clock, and miscellaneous analog controls.
- `DPCSSYS_CR2_RAWCMN_DIG_*`: common/raw PHY controls for MPLLA/MPLLB overrides, SSC controls, reset, SRAM init, firmware/PCS ID codes, RTUNE values, power-gating overrides, SUP analog overrides, and common state/status.
- `DPCSSYS_CR2_RAWLANE0_*` and `DPCSSYS_CR2_RAWLANE1_*`: per-lane raw PCS/PMA/FSM/IRQ/TX/RX control fields. Lane 0 and lane 1 definitions are highly parallel, covering TX/RX override inputs/outputs, PCS inputs/outputs, adaptation status, EQ overrides, FSM status/fast flags, interrupt status/clear/mask registers, PMA bridge controls, and ATE overrides.

The file has no executable logic, types, functions, or includes in this chunk. Its dependency direction is outward: C driver code includes this header to construct register writes and reads using stable symbolic bit positions. The paired `__SHIFT` and `_MASK` macros are intended for use with register-access helpers that shift field values into place, mask field values out, or perform read-modify-write operations.

Integration role is hardware ABI-facing. These constants encode the software contract with DCN 4.1.0 register layouts. The naming convention maps directly to register block, register name, field name, and suffix. Consumers likely pair these with address headers and register helper macros elsewhere in the AMDGPU DRM driver.

Risks:

- Any incorrect mask or shift can silently program the wrong PHY bit, affecting display link training, power sequencing, calibration, interrupts, or analog signal behavior.
- Many registers contain reserved fields with wide masks; callers must avoid writing reserved bits unless the hardware spec requires it.
- Lane-specific duplication increases copy/paste risk. Lane 0 and lane 1 layouts appear intentionally mirrored, but differences should be verified against the source register specification rather than assumed.
- Override-enable fields are common; setting an override value without the matching enable, or enabling an override with stale value bits, can produce misleading behavior.
- The chunk is partial, so include guards, generation metadata, adjacent address definitions, and helper usage are not visible.

Study notes:

- Treat this as generated register metadata, not hand-authored driver policy.
- Learn the pattern: `REGISTER__FIELD__SHIFT` gives the bit offset; `REGISTER__FIELD_MASK` gives the unshifted mask in register position.
- Focus on families when reading: `RAWCMN` is shared/common PHY state, `RAWLANE*` is per-lane PCS/PMA/FSM/IRQ, and `LANE3` is a specific lane’s analog/stat block.
- For debugging display PHY issues, the most relevant visible groups are RX/TX override fields, MPLL state/SSC controls, RTUNE values, FSM status/fast flags, IRQ masks/clears, and EQ/adaptation status fields.
