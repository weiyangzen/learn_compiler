# Chunk Research: chunk_b8bfc8581e37_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 97327-99845

## Scope

This chunk is a middle slice of the generated AMD DPCS 4.2.3 shift/mask header. It contains C preprocessor field definitions only: register field `__SHIFT` constants and `_MASK` constants for DPCS/DPCSSYS lane registers and C20 PHY CR0 supervisor/common registers. There are no functions, structs, enums, typedefs, executable statements, or include-guard boundaries in this requested range.

The range starts inside the `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` register group at `SIGDET_VREF_EXT_EN`, so the first fields of that register are in the previous chunk. It then covers the rest of the CR4 lane analog RX block, a large CR4 raw-lane digital PCS/FSM/IRQ/PMA/TX/RX control block, and the start of the `c20_phy_cr0_rdpcspipecrind` address block. The range ends at `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_TXDN_VAL_0__RESERVED_15_10__SHIFT`; the following `TXAVG_VAL_0` and later RTUNE lane value registers continue in the next chunk.

The chunk has 2,519 physical lines, 2,129 `#define` lines, 1,630 `__SHIFT` definitions, 499 `_MASK` definitions, 387 register heading comments, and one visible address-block marker.

## APIs And Data Defined

The public API is macro-only. Consumers paste symbolic register and field names into register-table initializers and bitfield helpers. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Register heading comments such as `//DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` group the field macros but do not create C symbols.

Major visible macro families are:

- `DPCSSYS_CR4_LANEX_ANA_RX_*`: analog receive clock/data-recovery, slicer, power, signal detect, calibration, ATB measurement/force, and reserved fields. Examples include CDR word-clock override, slicer odd/even controls, AFE/DFE/deserializer/loopback/fast-start enables, SQ threshold/response, calibration mux selection, and analog test bus measurement fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_*`: PCS transfer interface fields for TX/RX override input, PCS input, override output, PCS output, adaptation acknowledge/FOM, TX pre/main/post cursor direction, lane number, ATE override, RX EQ override, RX phase-2 calibration, term control, master MPLL loop, and loopback/data-valid overrides.
- `DPCSSYS_CR4_RAWLANEX_DIG_FSM_*`: lane firmware/state-machine override, status monitor, fast-state timing or step fields for RX startup/adaptation/calibration, continuous calibration/adaptation, TX common-mode/RX detect, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_*`: reset/request/rate/pstate/adaptation/phase-calibration/loopback/DCC/TX interrupt status and clear fields plus IRQ mask fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and PMA input/output fields, RTUNE control, MPHY override, and RX adaptation override output fields.
- `DPCSSYS_CR4_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, LOS/data enable override, DCC/offcan/adaptation status, and OCLA/UPCS OCLA fields.
- `C20_PHY_CR0_SUP_DIG_*`: CR0 supervisor digital register fields for IDCODE, refclk overrides, MPLLA/MPLLB divider, HDMI, PLL override/ASIC inputs, SSC values, VCO controls, supervisor override input/output, level controls, debug, ASIC input/output, RTUNE controls/status, clock/reset timing, PLL power/calibration state, PLL SSC outputs/config, and analog transfer status/override/control register fields.
- `C20_PHY_CR0_RAWCMN_DIG_*`: CR0 raw common digital fields for common control, clock gating, MPLL config/input, ATE ALU, firmware/static status, async/recal bank overrides, CTLE offset config, context selection and restore controls, context config sets for supervisor/MPLLA/MPLLB, AON SRAM/power-gating, MPLL tune/calibration/recalibration, AON supervisor override/input/output, common calibration status, and the first AON RTUNE value registers.

## Control Flow

This chunk has no local runtime control flow. Its values are consumed indirectly by display and PHY code that includes `dpcs_4_2_3_sh_mask.h` with the matching `dpcs_4_2_3_offset.h`.

The visible include path in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both DPCS 4.2.3 generated headers. That file also defines `DPCS_BASE__INST0_SEG*` constants and register-list expansion macros, then builds DCN 3.1.6 register, shift, and mask tables. The field macros in this chunk therefore affect control flow only when later code uses table entries to pack, mask, update, poll, or interpret MMIO register fields.

Typical consuming flow is:

1. DCN 3.1.6 resource code includes the generated DPCS offset and shift/mask headers.
2. Register-list macros select an offset macro from `dpcs_4_2_3_offset.h` and a field macro from this header.
3. Register access helpers combine a base segment, register offset, mask, and shift to update or read a hardware bitfield.
4. Hardware behavior changes in the DPCS/PHY lane or common block: TX/RX power state, PLL state, refclk, calibration, adaptation, interrupt masking, loopback, RTUNE, or debug capture.

## State And Data Effects

The header itself has no mutable software state and performs no reads or writes. The constants describe hardware register bit layout. When used by consumers, they influence:

- RX analog state: CDR/word clock, slicer controls, AFE/DFE/deserializer/loopback enables, signal qualification, calibration muxes, and ATB measurement/force.
- TX/RX PCS lane handshake state: reset/request, pstate, low-power detect, width, rate, MPLL selection/enables, DETRX, vboost/iboost, beacon, adaptation request/disable, phase calibration, data valid, and loopback fields.
- Lane FSM and calibration state: fast RX startup/adaptation/calibration step timing, continuous adaptation/calibration, TX DCC status, CR lock, common MPLL/RCAL status, and RX IQ phase offset.
- IRQ state: status and clear bits for RX/TX events, adaptation events, phase calibration events, lane mode, loopback, and DCC, plus IRQ mask bits.
- PMA/MPHY state: lane mode, TX/RX analog overrides, equalization/adaptation outputs, RTUNE controls, reference clock, PLL force/acknowledge, power-gating, and calibration/tune bank selection.
- C20 CR0 common state: supervisor refclk/PLL/SSC/HDMI override and ASIC inputs, RTUNE results, clock/reset power-up timing, MPLLA/MPLLB power and calibration state, analog control register fields, firmware/static status, context restore/selection, and AON common calibration flags.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; this chunk only defines field shifts and masks, not register offsets or base-index macros.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header and is the visible DCN 3.1.6 resource consumer in this repository.
- Address calculation depends on generated DPCS base constants such as `DPCS_BASE__INST0_SEG0` through `DPCS_BASE__INST0_SEG5`, visible in `dcn316_resource.c` and SoC IP offset headers.
- Higher-level consumers are the AMD display-core register table and MMIO helper patterns that use register offset, shift, and mask tables for read/modify/write operations.
- Closely related generated headers, especially `dpcs_4_2_0_sh_mask.h`, contain parallel register layouts. They are useful for comparison but are separate ASIC contracts and differ in details such as mask literal width.

## Risks And Invariants

- The key invariant is exact generated bit layout. A changed shift or mask can silently write the wrong bits in hardware while still compiling cleanly.
- Shift and mask pairs must remain semantically aligned. Some fields have a `__SHIFT` without a visible `_MASK` in this chunk because the register is single-field, because the paired mask is outside the requested boundary, or because the generator omitted masks for some C20 fields. Chunk-local pair checks must account for those patterns.
- The first register is split by the chunk boundary: `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` starts before line 97327. Any per-register summary for it needs the previous chunk for `OVRD_WORD_CLK_EN`, `WORD_CLK_EN_REG`, `PHDET_ODD_REG`, and `PHDET_EVEN_REG`.
- The range ends mid-series in `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_*`; follow-on RTUNE value registers are outside the chunk.
- Reserved and `NC*` fields are still part of the generated ABI. Treating them as free bits or removing them can break mask-table layout or hardware-safe read/modify/write behavior.
- Many override registers use paired value/enable fields, for example `*_OVRD_VAL` with `*_OVRD_EN`. Programming the value without the enable, or using the enable shift for the value, changes whether software or hardware controls a signal.
- Several domains are safety-critical for link bring-up: PLL/refclk, power-gating, reset, calibration, DCC, and RTUNE fields. Bad masks here can cause display link training failures, unstable clocks, missed interrupts, or bad lane equalization.
- Register names encode lane/common instance and block semantics. Renaming macros or changing suffix order breaks token-pasting consumers even if the numeric constants are preserved.
- This is a generated file. Manual edits risk divergence from the ASIC register database and related offset headers.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` and earlier CR4 analog TX/RX register groups.
- The next chunk contains the rest of `C20_PHY_CR0_RAWCMN_DIG_AON_RTUNE_*`, additional C20 PHY CR0 common registers, and eventually the file's later generated content and closing include guard.
- The matching register offsets and base indexes are outside this chunk in `dpcs_4_2_3_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- The high-level register-list macros that decide which of these fields enter DCN 3.1.6 tables are outside the chunk, mostly in display resource and hardware object headers.
- The authoritative hardware semantics for reserved fields, calibration sequences, PLL timing, and RTUNE result interpretation are not present in this generated header slice.
