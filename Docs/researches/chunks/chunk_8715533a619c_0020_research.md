# Chunk Research: chunk_8715533a619c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 46362-48876

## Scope

This chunk is a generated-style AMD NBIO 6.1 shift/mask header slice for PCIe PHY register fields. It contains C preprocessor constants only. The visible API items are `#define` macros ending in `__SHIFT` or `_MASK`, grouped under register-name comments such as `//DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0`.

The range starts inside the already-open `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1` field list and ends inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21`, with that final register missing its `DATA_MASK` in this chunk. Inside those boundaries it covers the rest of PHY x4 instance 0 lane 3 digital RX/TX and analog control/status field masks, then the beginning of common raw memory banks `CMN2` and `CMN3`.

The chunk contributes 2,029 `#define` lines across 487 visible register prefixes. It has no functions, structs, enums, include directives, include guards, or executable statements.

## APIs And Data Defined

- Lane 3 ASIC RX interface fields: `DIG_ASIC_RX_EQ_ASIC_IN_1`, `DIG_ASIC_RX_CDR_VCO_ASIC_IN_0/1`, `DIG_ASIC_RX_ASIC_OUT_0`, and override equalizer inputs `DIG_ASIC_RX_OVRD_EQ_IN_2/3`. These expose CTLE/DFE tap settings, VCO load/reference values, acknowledge/loss/valid/adaptation status bits, and DFE tap override fields.
- Lane 3 TX power-control fields: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, and `P2` plus `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_3`. These define per-P-state reference generator, VCM hold, analog/digital clock, reset, serial, data, and RX-detect enable bits, plus power-up timing fields.
- Lane 3 RX power-control fields: `DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, `RX_PWRUP_TIME_0` through `RX_PWRUP_TIME_2`, and `RX_PWRUP_CTL_0`. These cover LOS, AFE, clock regulator, DIV16P5, analog clock/DCC/deserializer/CDR enables, VCO reset/calibration/continuous-calibration controls, digital clock enable, and RX timing/override timing controls.
- Lane 3 RX VCO calibration fields: `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_0/1/2`, `RX_VCO_CAL_TIME_0/1`, and `RX_VCO_STAT_0/1/2`. Visible fields include calibration enable/mode/select controls, threshold/status limits, accumulation/count values, reference/VCO load values, and done/error flags.
- Lane 3 RX CDR/DPLL and LBERT fields: `DIG_RX_LBERT_CTL`, `DIG_RX_LBERT_ERR`, `DIG_RX_CDR_CDR_CTL_0` through `CTL_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, and `DIG_RX_DPLL_FREQ_BOUND_0/1`. These define loopback BERT mode/pattern/error counter controls, CDR/DPLL coefficients, lock/status flags, frequency readback, and frequency bounds.
- Lane 3 RX adaptation fields: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `ADPT_CFG_9`, `RST_ADPT_CFG`, and status registers for ATT/VGA/CTLE/DFE taps 1-5. They expose adaptation enable, thresholds, skip/preset/hold behavior, compare/idle/update controls, per-tap status values, and adaptation reset settings.
- Lane 3 slicer and DFE offset fields: even/odd high/low data VDAC offsets, error slicer level, bypass VDAC offsets, and even/odd slicer controls are represented as 16-bit or small packed fields.
- Lane 3 RX statistic/match fields: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, and `CAL_COMP_CLK_CTL`. These provide pattern/statistic match controls, masks, counters, sampled counts, and clock/calibration compare controls.
- Lane 3 digital-to-analog override/status fields: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, and `DIG_ANA_STATUS_*` groups define override outputs, selected override values, analog TX equalization, RX control/power/VCO overrides, RX DAC/calibration/scope/slicer/IQ controls, and digital-visible analog status.
- Lane 3 analog register fields: `LANE3_ANA_TX_*` and `LANE3_ANA_RX_*` groups expose analog test bus, override measurement, TX power/term/boost/clock/misc controls, RX ATB/IQ skew/DCC/power/CDR/mux/term/slicer/VREG controls, and related override-select/value fields.
- RAW common memory fields: `RAWCMN_DIG_MEM_CMN2_B0` through `CMN2_B7` are complete for `R0` through `R31`, each with `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`. `RAWCMN_DIG_MEM_CMN3_B0` and `CMN3_B1` are also complete for `R0` through `R31`; `CMN3_B2` is visible from `R0` through the `R21` shift line only.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants for driver code that writes, reads, or updates NBIO/PCIe PHY registers.

The typical consuming flow is:

1. AMDGPU NBIO or powerplay code includes `nbio_6_1_sh_mask.h` through local include wrappers.
2. Register-access helpers combine a register address macro, a field `__SHIFT`, and a field `_MASK`.
3. Callers encode values by shifting into place and masking, or decode hardware values by masking and shifting down.
4. Hardware-side behavior changes when consumers program the resulting MMIO or SMN register values.

Because the file is declarative, any behavioral effect is indirect. A wrong constant can make otherwise-correct driver code touch the wrong bit in a PCIe PHY lane, status register, calibration control, adaptation control, or raw PHY memory word.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define how consumers address bitfields in 16-bit-looking PHY registers stored in wider C integer constants.
- Visible controlled hardware state includes lane 3 TX/RX power state sequencing, RX VCO calibration, CDR/DPLL tracking, equalizer/adaptation controls, test/status counters, TX/RX analog override selection, and raw common PHY memory contents.
- Visible status data includes RX ASIC `ACK`, `LOS`, `VALID`, `ADAPT_STS`; RX VCO calibration status/done/error fields; CDR status; adaptation status for ATT/VGA/CTLE/DFE; statistic counters; and analog status fields.
- RAW common memory macros model opaque 16-bit `DATA` words. Their semantics are not decoded in this header; callers must know which firmware, PHY, or register-database entries those memory rows correspond to.

## Dependencies

- This header is included by local AMDGPU NBIO/powerplay code, including `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega10/Vega12 powerplay include files.
- It depends structurally on the neighboring generated NBIO files. `nbio_6_1_default.h` provides matching default values for visible names such as `smnDWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1_DEFAULT`, `...DIG_TX_PWRCTL_TX_PSTATE_P0_DEFAULT`, and `...RAWCMN_DIG_MEM_CMN3_B2_R21_DEFAULT`.
- Register addresses are not defined in this slice. Address/base information for consumers must come from adjacent generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, or other AMD register-access tables outside this chunk.
- The macro naming convention is part of the API: consumers and helper macros can paste tokens together from register and field names. Renaming any prefix or suffix can break compile-time lookup.
- Hardware semantics depend on the AMD NBIO 6.1 / DWC E12MP PHY register specification or generator database, neither of which is present in the line range.

## Risks And Invariants

- Shift/mask pairs must stay consistent. For each field, the mask width and position must match the shift; this is especially important for packed timing, coefficient, and status fields.
- Reserved fields are explicitly named and masked. Consumers should avoid treating `RESERVED_*` masks as writable feature bits unless the hardware specification says otherwise.
- Many register families repeat with only P-state, tap number, bank number, or row number changes. Generator or manual copy errors can compile cleanly while affecting the wrong P-state, DFE tap, RAW memory bank, or lane analog control.
- Several fields appear to be status, clear, reset, hold, or override-enable bits, not ordinary configuration. The header does not encode access policy, so read-modify-write helpers must preserve hardware-specific write-one-to-clear, self-clearing, or reserved-bit behavior known elsewhere.
- The analog override groups have paired enable/select/value fields. Programming a value without the corresponding override enable, or leaving an override enabled after calibration/test use, can disrupt normal PHY operation.
- TX/RX power-state and calibration timing fields participate in sequencing. Incorrect masks can alter reset timing, RX detect timing, VCO calibration timing, or CDR behavior in ways that look like link-training instability rather than a simple software fault.
- RAW common memory banks expose opaque `DATA` fields only. Automated tooling should not infer per-bit semantics from the repeated `0xFFFFL` masks.
- The range boundary cuts through two registers. Chunk-local validation cannot prove that `DIG_ASIC_RX_EQ_ASIC_IN_1` has all fields before line 46362 or that `RAWCMN_DIG_MEM_CMN3_B2_R21` is complete after line 48876.

## Unresolved Cross-Chunk References

- Lines before 46362 contain the comment and earlier context for `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`, plus preceding lane 3 ASIC RX input/equalizer registers. This chunk only sees the complete shift/mask pairs for CTLE pole, DFE tap1, and reserved bits, not the register's leading comment.
- Lines after 48876 contain at least the missing `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21__DATA_MASK` and likely the remainder of `CMN3_B2` plus later RAWCMN memory banks.
- The actual register offsets, address blocks, and SMN/MMIO access paths are outside this chunk. Some DWC PHY names have defaults in `nbio_6_1_default.h`, but their address definitions were not visible in this line range.
- Runtime code deciding when to program these fields is outside this header. Power sequencing, calibration polling, adaptation control, LBERT use, statistic counter collection, and raw memory programming policies must be resolved in NBIO/PCIe PHY consumer code or hardware documentation.
- The generator source is not visible here, so repeated bank layouts and reserved masks cannot be independently verified from this chunk alone.
