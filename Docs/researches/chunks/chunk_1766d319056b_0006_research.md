# Chunk Research: chunk_1766d319056b_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 12103-14535

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header slice. It contains preprocessor constants for 16-bit hardware register fields, not executable C. The visible API is the macro namespace for DPCS CR0 lane/common registers, where each register field is represented by a `__SHIFT` macro and usually a matching `_MASK` macro.

The range starts in the middle of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`, with only the later mask definitions visible after its shifts and first mask from the previous chunk. It ends in the first field of `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`; that register's remaining field and mask macros continue after this chunk.

## APIs And Data Defined

- Defines 2,147 macros in this line range: 1,108 `__SHIFT` macros and 1,039 `_MASK` macros.
- Defines field constants for the tail of the lane3 RX statistic block: sample count, seven statistic counters, calibration/comparator clock control, pattern match controls, statistic control 2, and statistic stop.
- Defines lane3 digital/analog TX constants for override outputs, termination code override, termination clock override, equalization override slices, analog status, DCC DAC override, TX power/measurement override, alternate bus/test bus fields, DCC control, term-code control, override clock, TX misc, and reserved TX registers.
- Defines RAW common (`RAWCMN`) constants for common reset/control, MPLLA/MPLLB override inputs, PLL bandwidth and SSC controls, lane FSM extension data, common control 1, MPLL state timing, TX calibration code, SRAM init status, OCLA, supplemental analog override, raw/firmware ID fields, always-on RTUNE tables, SRAM block-load control, power-gate override in/out, supplemental override, VREF status, reset handshake override/status, reference-range override, and miscellaneous common timing.
- Defines the full visible RAWLANE0 PCS transfer interface blocks: TX/RX override inputs and outputs, PCS input/output mirrors, RX adaptation ack/FOM, TX pre/main/post direction feedback, lane number, reserved registers, ATE override inputs, RX EQ override/delta IQ controls, TX/RX termination controls, RX phase-2 calibration, and additional ATE/master-MPLL loop/extended override fields.
- Defines RAWLANE0 FSM constants for FSM jump override, memory address/status monitors, fast calibration/adaptation one-bit controls, common calibration status, continuous calibration/adaptation controls, fast flags, CR register/memory locks, TX DCC flags/status, OCLA, TX EQ update flag, common RCAL status, and RX IQ phase offset.
- Defines RAWLANE0 IRQ constants for reset/request/rate/pstate/adaptation/phase-2-calibration/lane-mode/loopback/DCC/TX events, corresponding clear registers, and IRQ mask registers.
- Defines RAWLANE0 PMA and lane TX/RX control constants for lane/supplemental/PMA override in/out fields, TX/RX PMA inputs, lane RTUNE, MPHY override in/out, RX adaptation override output, TX FSM/clock/DCC continuous status, TX and UPCS OCLA, RX FSM/loss-of-signal/data-enable/adaptation/offcan status, and RX UPCS OCLA.
- Starts a second lane instance for RAWLANE1. The RAWLANE1 PCS and FSM blocks visible here mirror RAWLANE0 through `RAWLANE1_DIG_FSM_RX_IQ_PHASE_OFFSET`, then start `RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`.

## Control Flow

There is no local control flow. The file contributes constants that are consumed by AMDGPU display/PHY register access code through the preprocessor.

The implicit runtime flow is hardware programming outside this chunk:

- Driver code selects the DPCS 4.2.3 register map for the ASIC and uses companion address headers to locate CR0 DPCS registers.
- Register access helpers combine these shift/mask macros with field values to read, update, or decode MMIO register bits.
- Link PHY setup and diagnostics use lane3 TX/RX statistic, analog override, equalization, DCC, and status fields to tune or inspect the PHY.
- Common PHY control paths use RAWCMN PLL, reset, SRAM, RTUNE, VREF, power-gate, reference, and supplemental override fields to initialize and manage shared CR0 resources.
- Per-lane control paths use RAWLANE0/RAWLANE1 PCS, FSM, IRQ, PMA, TX_CTL, and RX_CTL fields to sequence resets, requests, rates, p-states, adaptation/calibration, loopback/test, and interrupt handling.

## State And Data Effects

- This chunk declares no storage and directly mutates no C state.
- The macros indirectly affect hardware state wherever used for MMIO writes. Incorrect field constants would silently target wrong bits in PHY control/status registers.
- Many registers are paired value/enable override patterns, such as `*_OVRD_VAL` with `*_OVRD_EN`, or ATE override value/enable pairs. Callers must update both sides coherently.
- Several fields expose handshake/status semantics: `ACK`, `REQ`, `RESET`, `DONE`, `INIT`, `CMNCAL_*`, `VREF_CAL_DONE`, `SRAM_INIT_DONE`, `PWR_STABLE`, `RES_REQ`, and `RES_ACK`.
- IRQ registers are split into event status, clear, and mask forms. Mask constants with similar names but different suffixes are not interchangeable.
- The RAWLANE0 and RAWLANE1 PCS/FSM field layouts are structurally duplicated in this slice. Instance prefixes remain part of the API because they select different hardware lanes.
- Most masks are 16-bit values with `L` suffixes. Some `DATA` fields expose only shifts without visible masks in this chunk, likely because the generator omitted masks for single/raw data fields or because the paired mask is outside the current line range.

## Dependencies

- Depends on companion DPCS register offset/address headers that define the actual MMIO addresses for the register names shown in comments and macro prefixes.
- Depends on AMDGPU/DC register access helpers that expect generated `_MASK` and `__SHIFT` naming conventions.
- Depends on the hardware register database that generated this file; this header does not encode access type, reset values, legal enumerations, timing requirements, or side-effect behavior.
- Depends on cross-file/link-training logic for legal values of rate, width, pstate, MPLL state, EQ gain/tap settings, CTLE boost/pole, DCC DAC codes, termination controls, VCO/reference load values, RTUNE values, IRQ mask policy, and ATE/test modes.
- The lane3-specific analog and statistic blocks depend on neighboring chunks for the complete lane3 register set.

## Risks And Invariants

- This is hardware ABI data. Manual edits are risky because a typo can compile cleanly but corrupt PHY initialization, calibration, link training, interrupt handling, or diagnostic readback.
- Every complete generated field should retain a consistent shift/mask pair. The start and end boundaries of this chunk intentionally break that invariant for registers split across chunks.
- Reserved fields are explicitly masked in many registers. Consumers should avoid writing nonzero reserved bits unless the hardware specification requires a preserved read-modify-write value.
- Override value and enable fields must be programmed together. Setting an override value without its enable bit, or leaving an enable bit asserted unexpectedly, can force stale test/calibration state.
- Repeated RAWLANE0 and RAWLANE1 definitions should remain synchronized unless the source hardware database intentionally diverges them. Copy/paste fixes across lane instances are especially error-prone.
- IRQ event, clear, and mask fields have highly similar names. Using an IRQ clear mask where a status or mask bit is expected can miss events or clear them at the wrong time.
- PLL, power-gating, reset, SRAM, VREF, RTUNE, and calibration fields are sequencing-sensitive. The macros alone do not describe required delays, polling loops, or safe ordering.

## Unresolved Cross-Chunk References

- Lines before 12103 contain the beginning of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`, including its shift definitions and `STAT_CNT_0_EN_MASK`.
- Lines after 14535 contain the rest of `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ` and the remaining RAWLANE1 IRQ/PMA/TX/RX blocks.
- Earlier chunks likely contain lane0-lane2 equivalents and the beginning of the lane3 RX statistic block; later chunks likely continue RAWLANE1 and additional lane/common instances.
- Companion register offset headers and driver call sites are outside this chunk, so exact MMIO addresses, programming sequences, and call paths remain unresolved.
- Legal values and side effects for PHY controls such as MPLL rate/SSC, TX/RX equalization, DCC DAC, power-gating, RTUNE, ATE, loopback, interrupt clear behavior, and calibration status must be resolved from hardware documentation or higher-level AMDGPU link/PHY code.
