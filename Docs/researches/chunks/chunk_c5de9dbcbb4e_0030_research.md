# Chunk Research: chunk_c5de9dbcbb4e_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 70512-72935

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield header slice. It contains only preprocessor constants and register-name comments: no functions, structs, storage objects, includes, or executable C control flow.

The visible API pattern is consistent across the range:

- `...__<FIELD>__SHIFT` defines the field bit offset.
- `...__<FIELD>_MASK` defines the field mask, normally within a 16-bit register value.

Within this line range there are 2,143 `#define` entries: 1,072 shift constants and 1,071 mask constants. The one-count mismatch is caused by the chunk boundaries: it starts after the shifts for one register and ends before the masks for another.

## APIs And Exports

The exported constants describe mask/shift metadata for `DPCSSYS_CR3_RAWLANE*` hardware register fields. They are consumed by AMDGPU register programming code together with companion register-address definitions outside this chunk.

The range covers:

- End of `RAWLANE1` interrupt clear/status definitions and the rest of lane 1 PMA, TX control, RX control, and ATE/PCS override groups.
- A full lane-shaped `RAWLANE2` block covering PCS transmit/receive overrides, PCS-facing input/output state, RX adaptation/equalization/phase calibration, FSM status/control, interrupt status/clear/mask registers, PMA-facing handshakes, TX/RX control, and ATE override groups.
- Beginning and most of the matching `RAWLANE3` block from PCS TX/RX override definitions through FSM, IRQ, PMA, TX control, and RX control definitions; the chunk stops inside `RAWLANE3_DIG_RX_CTL_UPCS_OCLA`.

Prominent exported register families include:

- `DIG_PCS_XF_*`: PCS cross-fabric TX/RX override, PCS input/output, lane number, reserved registers, ATE overrides, RX EQ/adaptation, TX/RX termination, and phase calibration fields.
- `DIG_FSM_*`: lane FSM override control, memory/status monitors, fast-state flags, common calibration status, DCC status, lock bits, OCLA enable bits, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*`: one-bit IRQ status and clear fields for reset, request, rate, pstate, adaptation, phase calibration, loopback, DCC on-demand, and TX request/reset, plus IRQ mask registers.
- `DIG_PMA_XF_*`: lane/supervisor PMA override and PMA-facing state, TX/RX request/reset/data-enable overrides, RTUNE request/ack, MPHY override fields, and RX adaptation PMA map overrides.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: TX FSM/clock/DCC/OCLA controls and RX FSM/LOS/data-enable/continuous-adaptation status controls.

## Control Flow

There is no software control flow in this chunk. The field names expose hardware protocols that outside code must sequence correctly:

- Override pattern: many registers pair a value field with an enable field, such as `*_OVRD_VAL` plus `*_OVRD_EN`, `*_ATE_OVRD_VAL` plus `*_ATE_OVRD_EN`, or lane-specific data-enable override value/en bits. A caller generally must set the value and enable fields together for the override to take effect.
- Request/acknowledge pattern: TX, RX, adaptation, RTUNE, and phase calibration definitions expose request, acknowledge, status, and clear fields. Examples include `REQ`, `ACK`, `RX_ADAPT_ACK`, `LANE_RTUNE_REQ`, `RTUNE_ACK`, `PH2_CAL_REQ_VAL`, and corresponding IRQ/IRQ clear bits.
- FSM observation/control pattern: `DIG_FSM_FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, `FAST_*`, `CMNCAL_*_STATUS`, and `CR_LOCK` fields provide low-level state-machine control or observability but do not encode the required driver-side ordering.
- Interrupt pattern: each one-bit IRQ status register usually has a matching `*_IRQ_CLR` register, and grouped mask registers expose per-event mask bits. Correct handling depends on external IRQ service code.

## State And Data Model

The state represented here is hardware register state, not software memory. The macro names divide it into several logical state clusters:

- Lane configuration state: `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state, and lane-number fields for PCS/PMA programming.
- TX state: reset/request handshakes, detect-RX request/result, beacon enable, async enable/data, TX data enable, TX clock enable/source, DWORD clock sync override, TX DCC continuous status, TX equalization update, and TX pre/main/post direction feedback.
- RX state: reset/request handshakes, RX data enable, RX valid, RX clock enable, LOS threshold/mask timing, adaptation request/continuous/off-cancel controls, adaptation FOM/ACK, AFE/DFE adaptation enables, RX EQ gain/attenuation/CTLE/DFE fields, VCO/ref load values, and phase calibration fields.
- PMA/PHY state: MPLLA/MPLLB lane/supervisor enables, TX/RX PMA acknowledge bits, RX/TX loopback enables, RTUNE handshakes, MPHY PWM/async/termination controls, PMA data enable overrides, and IQ phase adjust map override.
- FSM/calibration state: fast calibration/adaptation bits, continuous calibration/adaptation flags, common MPLL/RCAL init/done status, DCC flags/status, lock status, OCLA observation enables, and RX IQ phase offset.
- Reserved fields: many registers explicitly define `RESERVED_*` masks and shifts, commonly covering all unused high bits of a 16-bit register.

## Dependencies

This chunk is useful only when combined with external driver and generated-header context:

- Companion DPCS 4.2.3 register offset/address headers must provide the register addresses matching these mask/shift macro names.
- AMDGPU/DCN register access helpers are expected to combine these masks and shifts for read-modify-write operations.
- Hardware sequencing rules, valid enumerated values, and side effects are not present here; they must come from AMD hardware documentation or call sites.
- Adjacent chunks are required for complete per-register definitions at both boundaries.

There are no local include dependencies or direct symbol references inside this line range.

## Risks

- Boundary truncation: line 70512 begins in the middle of `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`; its `*_SHIFT` definitions are above this chunk. Line 72935 ends in the middle of `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA`; its masks are below this chunk.
- These constants are hardware ABI data. A wrong mask or shift can cause a read-modify-write to alter the wrong PHY/PCS bit.
- The lane prefixes are repetitive (`RAWLANE1`, `RAWLANE2`, `RAWLANE3`), and lane 2/lane 3 register families are structurally similar. Copy/paste or macro-selection mistakes can silently program the wrong lane.
- Override enable bits can force resets, requests, PLL state, loopback, data enable, termination, equalization, adaptation, and calibration behavior. Enabling an override with an incorrect value can disrupt link training or signal integrity.
- Reserved masks are exported but should generally be preserved unless hardware documentation explicitly permits writing them. Whole-register writes are riskier than masked updates.
- IRQ status/clear/mask fields are one-bit and similarly named; using a status mask where a clear mask is required, or clearing before sampling, can lose hardware events.

## Unresolved Cross-Chunk References

- Lines before 70512 contain the comment and shift constants for `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PH2_CAL_DIS_IRQ_CLR`; this chunk only has its two mask constants.
- Earlier chunks are needed to describe the start of the `RAWLANE1` PCS/FSM/IRQ sequence and to confirm whether lane 1 mirrors the complete lane 2 pattern.
- Lines after 72935 contain the masks for `DPCSSYS_CR3_RAWLANE3_DIG_RX_CTL_UPCS_OCLA` and then continue into additional `RAWLANE3` ATE/PCS definitions.
- Companion address headers and higher-level AMDGPU call sites are outside this file slice, so this chunk cannot identify MMIO addresses, runtime call paths, valid field values, or required programming order by itself.
