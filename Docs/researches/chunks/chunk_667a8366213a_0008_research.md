# Chunk Research: chunk_667a8366213a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 16704-19125

## Scope

This chunk is part of a generated AMD DPCS 4.2.2 shift/mask register header. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,086 `#define` macros: 1,043 `__SHIFT` constants and 1,043 `_MASK` constants across 337 visible register-name groups.

The range begins inside the `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` register group and ends after the first `__SHIFT` macro for `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN`. It covers:

- Most of the `RAWLANE3` digital PCS/PMA lane interface, FSM, IRQ, TX control, RX control, and ATE override field definitions.
- Complete `RAWAONLANE0` analog/always-on lane field definitions visible from AFE/DFE adaptation through signal-detect, firmware config, lane transceiver mode, and TX DCC config.
- Complete `RAWAONLANE1` analog/always-on lane field definitions for the same visible pattern as lane 0.
- The first half of `RAWAONLANE2`, from AFE/DFE adaptation fields through `LANE_CMNCAL_RCAL_STATUS`, plus the first shift of `TXRX_OVRD_IN`.

## APIs

The exported API is a flat macro namespace used by AMDGPU register programming code:

- `REGISTER__FIELD__SHIFT` gives the bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the matching mask, usually for a 16-bit register payload within a 32-bit C literal with the `L` suffix.
- Register ownership is encoded in long generated names such as `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`, `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*`, `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*`, and `DPCSSYS_CR0_RAWAONLANE0/1/2_DIG_*`.

Important macro families in this chunk:

- `RAWLANE3_DIG_PCS_XF_*`: PCS cross-function TX/RX request, reset, P-state, rate, width, low-power, MPLL selection/enable/state, DETRX, beacon, vboost, iboost, RX adaptation, VCO/reference load overrides, lane number, reserved fields, ATE override fields, RX EQ controls, phase-2 calibration, TX/RX termination controls, loopback, data-enable, and async-data override fields.
- `RAWLANE3_DIG_FSM_*`: FSM override controls, memory address and status monitors, fast-path calibration/adaptation controls, fast flags, common calibration MPLL/RCAL status, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, and RX IQ phase offset fields.
- `RAWLANE3_DIG_IRQ_CTL_*`: IRQ status and clear fields for reset return, RX reset/request/rate/P-state/adaptation/phase-2 calibration, lane transceiver mode, RX-to-TX serial loopback, DCC on-demand, and TX reset/request, plus IRQ mask registers.
- `RAWLANE3_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and input fields, lane retune control, MPHY override fields, and RX adaptation override outputs.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM controls, clock controls, DCC/offset-continuous adaptation status, LOS masking, data-enable override, and UPCS/OCLA fields.
- `RAWAONLANE0_DIG_*` and `RAWAONLANE1_DIG_*`: AFE offset, RX adaptation, DFE reference/offset/tap, RX phase/IQ, MPLL coarse tune and disable, power-up done, calibration status, fast flags, adaptation controls, TX/RX disable override, LOS and signal-detect filters, RX override output status, signal-detect calibration/code, VREF/calibration code, RX DCC code banks, TX DCC bank access, MPLL bandgap control, firmware config, lane transceiver mode, RX signal-detect config, and TX DCC config fields.
- `RAWAONLANE2_DIG_*`: the same AFE/DFE/adaptation/fast-flag/common-calibration prefix as lanes 0 and 1, but only up through the first `TXRX_OVRD_IN` shift in this chunk.

These macros do not expose register addresses. They must be paired with the companion `dpcs_4_2_2_offset.h` address definitions and with AMDGPU register helper code that packs or extracts values using the generated shift/mask pair.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time flow is:

1. Driver code includes the DPCS 4.2.2 offset and shift/mask headers for a supported ASIC.
2. Callers choose a register address from the companion offset header.
3. Callers use the matching `__SHIFT` and `_MASK` macros from this file to compose MMIO writes, extract MMIO reads, or update individual fields.

The definition order follows generated hardware register order rather than runtime call order:

1. Continue from the previous chunk into `RAWLANE3` PCS TX override input definitions.
2. Define `RAWLANE3` PCS RX/TX, ATE, FSM, IRQ, PMA, TX control, and RX control field groups.
3. Define `RAWAONLANE0` analog/adaptation/calibration/status/control groups.
4. Repeat the same `RAWAONLANE1` group layout.
5. Start the same `RAWAONLANE2` group layout, ending in the middle of `TXRX_OVRD_IN`.

Within a register group, generated `__SHIFT` macros normally appear before the matching `_MASK` macros. The first group is partial because its comment header and first two shift macros are just before the requested line range. The last group is also partial because only `RX_DISABLE_OVRD_VAL__SHIFT` is inside the requested range.

## State

This header describes hardware register state, not mutable C state. Visible state categories include:

- Link/lane PCS state: TX/RX request and acknowledge, resets, P-state, low-power disable, data width, rate, master MPLL state, MPLL A/B selection/enable, DETRX request/result, and lane number.
- Override state: PCS/PMA override enable/value pairs for reset, request, DETRX, VBOOST, IBOOST, beacon, data enable, async data, serial loopback, RX equalization, TX/RX termination, signal detect, VCO/reference load, TX/RX disable, lane transceiver mode, and MPHY-related controls.
- Calibration and adaptation state: RX AFE/DFE adaptation flags, RX adaptation request/continuous/offcan controls, RX adaptation FOM/IQ/tap/CTLE/VGA/ATT values, phase and slicer controls, fast calibration flags, continuous calibration flags, common MPLL/RCAL status, DCC controls and DCC calibration code banks.
- IRQ state: per-event IRQ bits, clear bits, and mask bits for RX, TX, lane-mode, phase-2 calibration, adaptation, serial loopback, DCC, and reset-return events.
- Monitoring/debug state: FSM memory address and status monitor, OCLA and UPCS OCLA controls, CR lock, stats, firmware MM/adaptation/calibration config fields, and generated reserved fields.
- Analog/power state: MPLL coarse tune, MPLL disable, MPLL bandgap control, initial power-up done, RX VREF generator enable, IOFF/ICONST/VREF calibration codes, signal-detect filters and outputs.

The state transitions implied by names such as reset, request, IRQ clear, calibration start/done, power-up done, DCC control, and override enable are not implemented here. This header only gives field positions and masks; ordering, side effects, polling semantics, write-one-to-clear behavior, and legal values are defined in hardware documentation and driver code outside this chunk.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` supplies the corresponding register addresses.
- AMDGPU low-level register helper macros/functions are needed to combine these masks and shifts with MMIO read/write operations.
- ASIC-specific display/link training and PHY control code supplies sequencing, lane selection, register access locking, delay/polling, reset ordering, IRQ handling, and value validation.
- Hardware generator metadata or register documentation is required for legal values of multi-bit fields such as `PSTATE`, `WIDTH`, `RATE`, `IBOOST_LVL`, RX LOS thresholds, VCO/reference load values, adaptation control words, DCC code values, signal-detect filter fields, firmware config bits, and lane transceiver mode.
- Adjacent chunks are required to complete the first and last register groups in this line window.

## Risks And Edge Cases

- The first visible register group is incomplete: `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN__RESET__SHIFT` and `__REQ__SHIFT`, plus the register comment, are in the previous chunk. Consumers must not infer a two-field omission from this chunk alone.
- The final visible register group is incomplete: only `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN__RX_DISABLE_OVRD_VAL__SHIFT` appears here; the remaining shifts and all masks are in the next chunk.
- Macro names are very repetitive across `RAWLANE3` versus `RAWAONLANE0/1/2` and across AFE/DFE/DCC calibration banks. A mismatched lane prefix can compile while programming the wrong hardware lane.
- Generated reserved fields such as `RESERVED_15_4` and `RESERVED_15_15` have masks, but writing non-reset values to reserved bits can be unsafe unless the driver has explicit hardware guidance.
- Many fields are side-effecting controls or status acknowledgements, especially reset, IRQ clear, DCC control, calibration, power, and override enable bits. The mask header does not encode read-only/write-only/write-one-to-clear/latch semantics.
- The macros are untyped integer constants. Callers must mask values before shifting, preserve the expected register width, and avoid sign or width assumptions from the `L` suffix.
- Similar field layouts repeat across DPCS generations in sibling headers. Reusing field names or masks across ASIC versions without matching the correct offset and sh/mask header can introduce silent register programming bugs.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_883af6d9da0e_0007` contains the start of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, including the register comment and the `RESET` and `REQ` shift macros immediately before line 16704.
- Previous chunk `chunk_883af6d9da0e_0007` also contains the end of `RAWLANE2`, so whole-file synthesis should distinguish the `RAWLANE2` tail from the `RAWLANE3` body that starts in this chunk.
- Next chunk `chunk_0bd13702d792_0009` continues `DPCSSYS_CR0_RAWAONLANE2_DIG_TXRX_OVRD_IN` with the remaining disable override shifts and masks, then likely continues the rest of the `RAWAONLANE2` pattern.
- Later chunks are needed to determine whether `RAWAONLANE3` repeats the lane 0/1/2 analog pattern and to summarize the full lane coverage of the oversized header.
- Runtime use sites and the companion offset header are needed to determine which of these generated fields are actively programmed by the driver and which are exposed only for completeness.
