# Chunk Research: chunk_1228cdc9b2dd_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 144142-146631

## Scope

This chunk is a generated AMD DCN 3.2 register shift/mask header slice. It contains C preprocessor constants only, not executable logic. The visible API is the macro namespace for `C20_PHY_CR2_RAWLANEAON*` PHY register fields, where each macro names a hardware register field and provides either a `__SHIFT` bit position or a `_MASK` bit mask.

The range starts in the middle of `C20_PHY_CR2_RAWLANEAON0_DIG_TX_MEM_BREAKPOINT_2`, with trailing mask definitions for `BREAKPOINT_EN` and the reserved high bit. It then covers a large contiguous run of RAWLANEAON0 TX/RX digital PHY controls, crosses into RAWLANEAON1 at `C20_PHY_CR2_RAWLANEAON1_DIG_TX_FW_STATES_0`, and ends inside `C20_PHY_CR2_RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1` after its shift definitions but before its masks.

## APIs And Data Defined

- Defines 2,073 preprocessor macros in this line range: 1,037 `__SHIFT` macros and 1,038 `_MASK` macros, organized by 417 register comment sections.
- Covers RAWLANEAON0 TX SRAM recovery, CCA timing, startup/continuous algorithm skip controls, fast flags, HP protection, lane transceiver mode overrides, power-up done, disable override, MPLLA/MPLLB DCC calibration banks, calibration-done status, DCC code readback/selection, and TX input status.
- Covers RAWLANEAON0 RX startup calibration/adaptation controls, continuous algorithm controls, fast flags, VDAC/IDAC offsets, AFE trim and offset fields, RX DCC/IQ calibration banks, DCC code registers, IQ/adaptation limits, adaptation result banks, TX-derived threshold controls, adaptation control registers 0-28, CDR detector/recovery controls, overrides, signal-detect filtering, PMA override outputs, and RX input/output status.
- Starts RAWLANEAON1 with TX firmware state flags, breakpoint, SRAM recovery, CCA timing, startup/continuous algorithm controls, fast flags, HP protection, lane transceiver mode, power-up/disable controls, MPLLA/MPLLB DCC calibration banks, TX calibration status, DCC code/selection, and TX input status.
- Covers the early RAWLANEAON1 RX region through calibration/adaptation setup, VDAC/IDAC offsets, RX DCC/IQ calibration banks 0-3, DCC code registers, IQ/adaptation controls, and adaptation result banks up to the beginning of `RX_ADPT_CTLE_BANK_1`.
- Most registers are 16-bit field layouts with masks such as `0x0001L`, `0x00FFL`, `0xFF00L`, and reserved masks used to describe unused upper bits. Repeated banked registers use banks 0-3 for calibration data and banks 0-1 for the adaptation result region visible here.

## Control Flow

There is no local control flow. The only compile-time behavior is macro substitution when other AMDGPU DC code includes this generated header.

The implicit runtime flow is hardware programming outside this chunk:

- Driver code selects the DCN 3.2 ASIC register map and includes this mask header with companion address headers.
- PHY programming helpers use these macros to pack field values before MMIO writes and unpack status values after MMIO reads.
- TX setup paths can use the TX SRAM recovery, algorithm skip, fast-mode, lane mode, DCC calibration, and calibration status fields while initializing or retuning a link lane.
- RX setup and training paths can use the RX startup/adaptation controls, AFE offsets, DFE/IQ/DCC calibration banks, signal-detect, CDR, and override fields while detecting, equalizing, and monitoring a lane.

## State And Data Effects

- The chunk declares no storage and directly mutates no C or hardware state.
- The macros indirectly affect MMIO state wherever consumers combine a value with the corresponding mask and shift. Incorrect constants can silently write the wrong hardware bits or decode status incorrectly.
- Many field groups represent stateful PHY operations: SRAM recovery counters and addresses, calibration bank selection, full-rate/half-rate DCC codes, calibration-done bits, adaptation done bits, signal-detect state, CDR recovery timing, and override enable/value pairs.
- RAWLANEAON0 and RAWLANEAON1 names are separate lane/instance namespaces. Their repeated register layouts are similar but not interchangeable because the macro prefix selects a different hardware lane instance.
- Reserved masks are part of the generated field contract. Callers should avoid setting reserved bits unless a hardware sequence explicitly requires preserving readback values.

## Dependencies

- Depends on companion generated DCN 3.2 register offset/address headers for the same `C20_PHY_CR2_RAWLANEAON*` register names.
- Depends on AMDGPU DC register access macros that expect paired `__SHIFT` and `_MASK` definitions, such as generated `REG_SET`, `REG_UPDATE`, and `REG_GET` style call sites.
- Depends on the hardware register database that generated this file for legal field widths, reset values, access types, and semantic meanings.
- Depends on adjacent chunks for complete logical register blocks at both boundaries: the chunk begins after part of `RAWLANEAON0_DIG_TX_MEM_BREAKPOINT_2` and ends before the masks for `RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1`.
- Depends on higher-level PHY/link code and firmware sequencing for the meaning of algorithm skip bits, DCC calibration banks, DFE tap offsets, CDR timing, HP protection, lane transceiver modes, and signal-detect controls.

## Risks And Invariants

- Manual edits are high risk because this file is hardware ABI data. A wrong mask or shift can compile cleanly while breaking link training, calibration, or status reporting.
- Every complete field block should keep a matched shift and mask pair. This chunk intentionally shows unpaired fields at boundaries because it starts and ends mid-block.
- Repeated bank layouts must remain synchronized across banks and lane instances unless the hardware database intentionally diverges them.
- Override registers usually pair a value bit or field with an override-enable field. Consumers must set both consistently or the programmed value may be ignored, or an override may remain active unexpectedly.
- Calibration and adaptation status fields such as `CAL_FULL_DONE`, `CAL_HALF_DONE`, `RX_CAL_DONE`, `RX_ADAPT_DONE`, and valid bits must be treated as status/control-sensitive. Polling code must use the correct lane instance and bank.
- Full-rate/half-rate and CM/DIFF fields share 16-bit registers with low-byte/high-byte packing. Mixing masks between the paired fields would corrupt calibration code selection.
- DFE tap and offset fields have different widths, for example tap1 uses a wider mask than taps2-5, while many tap1 offset variants use 6-bit masks. Consumers cannot assume all DFE fields share the same width.

## Unresolved Cross-Chunk References

- Lines before 144142 contain the earlier `C20_PHY_CR2_RAWLANEAON0_DIG_TX_FW_STATES_1` and the beginning of `RAWLANEAON0_DIG_TX_MEM_BREAKPOINT_2`, including the breakpoint address shift/mask.
- Lines after 146631 contain the masks for `C20_PHY_CR2_RAWLANEAON1_DIG_RX_ADPT_CTLE_BANK_1` and subsequent RAWLANEAON1 RX adaptation/override/status definitions.
- The companion register address macros for these field names are outside this chunk.
- The actual call sites that program TX/RX PHY calibration, adaptation, CDR, signal detect, and override sequences are outside this generated header.
- Legal enumerations and timing/value ranges for fields such as lane transceiver mode, skip algorithm flags, DCC range values, VDAC/IDAC offsets, DFE tap codes, CDR detector mode, and signal-detect filter thresholds are not defined here.
