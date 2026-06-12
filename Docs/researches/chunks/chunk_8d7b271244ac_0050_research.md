# Chunk Research: chunk_8d7b271244ac_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 121369-123770

## Scope

This chunk is a generated shift/mask slice for AMD NBIO 6.1 `DWC_E12MP_PHY_X4_NS_X4_3` PHY registers. It contains only preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS`: line 121369 is the `FAST_SUP_MASK` field after the shifts and earlier fast-flag masks were already defined in the previous chunk. It then covers the tail of `RAWLANE1`, all visible `RAWLANE2`, most of `RAWLANE3`, and the beginning of `SUPX` common/supervisor MPLL programming. It ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0` after the `FREQ_0_OVRD__SHIFT`; the masks for that register continue on the next lines outside the chunk.

Within the requested range there are 2,071 visible `#define` lines and 331 visible register-comment lines. The constants use the generated AMD convention:

- `REGISTER__FIELD__SHIFT` gives a bitfield start position.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask, usually as a 16-bit hex value with an `L` suffix.
- `RESERVED_*` fields document unused bit regions that consumers should generally preserve during read-modify-write operations.

## APIs And Data Defined

The public API surface is a set of C preprocessor symbols for bitfield encoding and decoding. These symbols are meant to be consumed with the matching NBIO offset/default/SMN headers and AMD register access helpers through literal names or token-pasting macros.

Major visible register families include:

- `RAWLANE1_DIG_AON_*` tail fields: fast status masks, DFE tap adaptation values, even/odd slicer controls, lane common-calibration status, adaptation control words `ADPT_CTL_0` through `ADPT_CTL_7`, RX IRQ request/status/clear/mask fields, PMA lane/supervisor/TX/RX override handshakes, TX/RX control FSM fields, LOS mask timing, and adaptation/off-cancellation continuous status.
- `RAWLANE2_DIG_PCS_XF_*`: PCS-to-PMA TX/RX override inputs, PCS input/output status, RX VCO load/low-frequency override, RX loss threshold/reference load/adaptation continuous override fields, RX equalizer/DFE/CTLE fields, RX adaptation acknowledgement/FOM, TX pre/main/post direction fields, and lane number.
- `RAWLANE2_DIG_FSM_*`: FSM jump/override control, memory-address monitor, FSM status monitor, individual fast-path flags for RX startup/adaptation/calibration, fast supervisor/TX/RX operations, and common-calibration status.
- `RAWLANE2_DIG_AON_*`: AFE/DFE IDAC/VDAC offset fields, phase-adjust fields, MPLLA/MPLLB coarse tune values, RX/TX RTUNE values, initial power-up done, RX adaptation values for ATT/VGA/CTLE/DFE taps, adaptation done, fast flags, slicer controls, lane calibration status, generic adaptation control words, IRQ control, PMA override handshakes, and TX/RX control timing/status fields.
- `RAWLANE3_DIG_PCS_XF_*`, `RAWLANE3_DIG_FSM_*`, and `RAWLANE3_DIG_AON_*`: the same repeated per-lane PCS, FSM, AON, IRQ, PMA override, TX control, and RX control patterns for raw lane 3.
- `SUPX_DIG_*` beginning fields: IDCODE low/high, JTAG lane select, bitbang control, SRAM bypass/checksum/done/start address controls, APB error/configuration/protection, raw/firmware version fields, MCU chip-selection and bank controls, boot bypass/SRAM power-gate controls, raw-lane enable and calibration/RTUNE status, context restore/request/status, PMA calibration bank controls, AON fast flag and FSM enable/valid/status fields, APB timeout, restore-status metadata, SRAM powerup and PG/boot selection controls, supervisor override, and MPLLA/MPLLB power-control, calibration, timing, coarse-tune, and spread-spectrum control fields.

Many registers are paired value/enable or request/acknowledge definitions. Examples include `*_OVRD_VAL` with `*_OVRD_EN`, `*_REQ` with `*_ACK`, `*_IRQ` with `*_IRQ_CLR`, and MPLL calibration/status fields such as `EXT_CAL_DONE`, `MPLL_CAL_RDY`, `MPLL_RST`, and `MPLL_ANA_EN`.

## Control Flow

There is no direct runtime control flow in this chunk. It contributes compile-time constants used by other NBIO/amdgpu code when constructing MMIO or SMN register accesses.

The implied consumer flow is:

1. A driver source includes `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and sometimes `nbio_6_1_default.h` or `nbio_6_1_smn.h`.
2. Driver register helpers select an NBIO register by offset and use these `*_SHIFT` and `*_MASK` macros to pack, extract, or preserve fields.
3. Read-modify-write consumers combine masks with live register values so reserved bits and unrelated lane fields are not damaged.
4. Hardware state changes happen in the NBIO/PHY block, not in this header.

The chunk therefore influences behavior indirectly. Incorrect numeric values or wrong symbol usage can still compile while causing consumers to write the wrong lane, override enable, calibration control, PLL timing field, or reserved bit.

## State And Data Effects

The chunk itself has no mutable software state. It describes hardware state fields for lane-level PHY and supervisor/common registers.

Visible hardware state categories include:

- Per-lane RX adaptation and calibration state: ATT/VGA/CTLE/DFE values, DFE taps, slicer controls, IQ/phase adjustments, adaptation done/ack/FOM, off-cancellation and adaptation continuous status.
- Per-lane PCS/PMA handshake state: TX/RX reset/request/ack bits, rate/width/pstate/LPD fields, MPLL select/enables, CDR/VCO load and low-frequency indicators, TX detect result, PMA lane override and supervisor state.
- Per-lane IRQ state: RX reset/request/rate/pstate/adaptation request/adaptation disable IRQ indicators, clear bits, and mask bits.
- Per-lane FSM state: FSM override and jump controls, memory-address monitor, status bits for command-ready, ALU overflow, zero result, wait-counter zero, and read/write-mask disable status.
- Supervisor/common state: JTAG and bitbang selection, APB error/protection/configuration, firmware/raw version metadata, MCU/SRAM boot and power-gate controls, raw-lane enables, restore/context status, AON fast flags, common calibration and RTUNE status, APB timeout, and SRAM powerup metadata.
- MPLLA/MPLLB state: power-control calibration, external calibration, override selection, clock enables, fast power/lock controls, FSM/status bits, stabilization and power timing thresholds, coarse tune, skip-cal coarse tune, and spread-spectrum phase/frequency controls.

Read/write permissions, reset values, side effects, and sequencing requirements are not encoded in this chunk. Field names imply likely status-only fields for names ending in `_STATUS`, `_STAT`, `_DONE`, `_ACK`, `_OUT`, `*_MON`, or version/idcode names, while `*_CTL`, `*_OVRD`, `*_REQ`, `*_CLR`, timing-threshold, calibration, and enable fields are likely control fields. That classification is inferential and requires driver use or hardware documentation for confirmation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the matching register offsets; this chunk provides field layout only.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` likely provides reset/default values for the same register block.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h` provides SMN addressing symbols for NBIO 6.1.
- Direct includes of `nbio_6_1_sh_mask.h` are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- Actual register access depends on AMDGPU/NBIO MMIO or SMN helper macros outside this header.
- The values appear generated from an ASIC register database. The generator or hardware register specification is the authority for exact bit positions and reserved ranges, not this chunk by itself.

## Risks And Invariants

- Numeric fidelity is the core invariant. These packed 16-bit masks and shifts often share one register among many fields, so a one-bit error can corrupt adjacent controls.
- Lane identity must be preserved. This chunk contains repeated `RAWLANE1`, `RAWLANE2`, and `RAWLANE3` symbols with very similar field layouts; using the wrong lane macro can compile cleanly and program the wrong physical lane.
- Value and enable fields must be paired correctly. Many overrides have both `*_OVRD_VAL` and `*_OVRD_EN`; writing only the value may have no effect, while enabling the wrong value may force an unsafe PHY state.
- IRQ status and clear fields are separate. The similarly named `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` macros should not be interchanged.
- Reserved masks should be treated as layout documentation. Consumers should preserve reserved bits unless a hardware programming guide says otherwise.
- Supervisor and lane fields live in the same generated header but have different scopes. `SUPX_DIG_*` common/MPLL fields should not be treated as per-lane fields.
- Naming is generated and exact. Case-sensitive fields such as `SUPX_DIG_IDCODE_LO__data__SHIFT` use lowercase `data`, and very long MPLL timing names encode multiple subfields in a single register. Renaming or normalizing these symbols would break consumers.
- This chunk starts and ends mid-register definition, so chunk-local completeness checks will falsely report missing shift/mask pairs unless neighboring chunks are included.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS` is before line 121369. The register comment, all `*_SHIFT` fields, and the earlier fast-flag masks through `FAST_RX_DFE_ADAPT_MASK` are in the previous chunk.
- The start of the `RAWLANE1` AON group is outside this range; earlier `RAWLANE1` PCS/FSM/AON definitions are needed to understand the complete lane-1 layout.
- The chunk ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0`. Lines 123771-123774 define the reserved shift and masks for that register, and later lines continue with `MPLLB_SSC_SS_FREQ_1` and analog MPLL fields.
- Later chunks are needed for the remainder of `SUPX_ANA_*` and any following NBIO 6.1 PHY/register families.
- Absolute register addresses, base indices, reset values, and SMN/MMIO routing require `nbio_6_1_offset.h`, `nbio_6_1_default.h`, `nbio_6_1_smn.h`, and the consuming driver code.
- Hardware access permissions and required programming sequences for lane power, PLL calibration, RTUNE, AON SRAM, and IRQ handling are not available from this mask header alone.
