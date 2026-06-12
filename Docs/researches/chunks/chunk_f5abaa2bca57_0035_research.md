# Chunk Research: chunk_f5abaa2bca57_0035

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 84014-86535

## Scope

This chunk is a generated register-field mask/shift slice for AMD NBIO 6.1 ASIC register definitions. It contains no executable functions, types, inline helpers, or control statements. Its public surface is a large set of C preprocessor constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, consumed by driver code that assembles or decodes MMIO register values.

The visible register families are:

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*`: tail of common PHY memory tables, line 84014 through 84986.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_*`: common digital reset and MPLL A/B bandwidth or spread-spectrum override fields, line 84989 through 85039.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWLANEX_DIG_*`: per-lane PCS, FSM, AON calibration/adaptation, IRQ, PMA, TX control, and RX control fields, line 85040 through 85837.
- `KPFIFO1_*`: KPFIFO primary TX FIFO and PCS/PMA soft reset fields, line 85840 through 85942.
- `KPNP_SNPS1_*`: KPNP hardware identity, lane request/status, PMA controls, soft resets, and reset control fields, line 85945 through 86058.
- `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_*`: start of the next PHY x4 supervisor digital block, line 86059 through 86535.

## APIs And Exports

The chunk exports only macros. Each field generally has two constants:

- `__SHIFT`: bit offset of the field inside the register.
- `_MASK`: bit mask for the field before or after shifting, depending on local register access helper convention.

Most `DWC_E12MP_PHY_*` masks are 16-bit values ending in `L`, such as `0xFFFFL`, `0x0001L`, or `0xFC00L`. The `KPFIFO1_*` and `KPNP_SNPS1_*` blocks use 32-bit masks for wider control/status registers, such as lane FIFO controls and PHY identity fields.

Notable exported fields include:

- Common PHY memory data registers: every visible `RAWCMNX_DIG_MEM_CMN5_*` and `RAWCMNX_DIG_MEM_CMN6_*` register maps the whole low 16 bits as `DATA`, with `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`.
- Common reset and PLL override fields: `PHY_FUNC_RST`, `MPLLA_BW_OVRD_VAL/EN`, `MPLLB_BW_OVRD_VAL/EN`, `MPLLA/MPLLB_SSC_RANGE`, `FRACN_CTRL`, `SSC_CLK_SEL`, and `SSC_*_OVRD_EN`.
- PCS TX/RX handshake and override fields: `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state bits, reset/request override pairs, adapt enable bits, VCO load/low-frequency override fields, direction fields for TX pre/main/post settings, lane number, and PCS/PMA ack/status fields.
- FSM and calibration fields: override control fields, memory address/status monitor fields, fast-state flags for RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO stages, TX common-mode and RX-detect stages, supervisor fast state, and common calibration status.
- AON calibration/adaptation fields: analog and DFE offset registers, phase adjust maps, MPLL coarse tune values, RTUNE values, power-up/adaptation done state, RX adaptation values for ATT/VGA/CTLE/DFE taps, slicer controls, and lane common-calibration status.
- IRQ fields: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ bits, matching clear bits, and the aggregate IRQ mask register.
- PMA and TX/RX control fields: lane MPLL enable override paths, supervisor state override, PMA TX/RX request/reset override and acknowledge fields, lane RTUNE request, TX FSM timing/allow flags, TX clock control, RX FSM enable/rate-change behavior, LOS/data-enable timing, and continuous status enables.
- KPFIFO/KPNP fields: FIFO link ID/read pointer/depth/bypass/init/standalone/debug bits for lanes 0-3, soft reset bits, hardware version/PHY identity, lane request/ack bits for four lanes, PMA lane disables, lane/full resets, and reset-control flags.
- X4_2 supervisor fields: ID code, reference clock override, MPLLA/B override and ASIC input mappings, supervisor override out, analog override outputs, calibration control, MPLL power state/status fields, timing thresholds, coarse tune, skip-cal tune, and spread-spectrum phase/frequency fields.

## Control Flow

There is no runtime control flow in this chunk. The implied usage pattern is data-driven:

1. Driver code includes this header and a companion address-definition header for the same ASIC block.
2. Callers use `*_MASK` and `*__SHIFT` pairs to compose field values for writes or to decode field values from reads.
3. Hardware implements the actual sequencing: reset handshakes, TX/RX request/ack transitions, MPLL calibration, spread-spectrum control, RX adaptation, FIFO behavior, IRQ latching/clearing, and PMA/PCS state transitions.

The only ordering in this chunk is register-map ordering. Related registers are grouped in contiguous address blocks and often come in input/override/output/status triplets, for example PCS TX/RX override-in, PCS-in, override-out, and PCS-out groups.

## State Model

The macros describe hardware register state rather than software state:

- Common memory tables expose opaque 16-bit `DATA` fields for PHY common memory banks. This chunk starts mid-bank at `CMN5_B4_R27` and continues through `CMN6_B6_R31`.
- Reset and request fields represent control state for PHY function reset, lane TX/RX requests, soft resets, and reset-return requests.
- Handshake state appears in paired request and acknowledge/status fields, such as PCS/PMA `REQ`/`ACK`, KPNP lane `Ln*TxReq` and `Ln*TxAck`, and KPNP lane `Ln*RxReq` and `Ln*RxAck`.
- PLL state includes override enable/value pairs, power-up/lock shortcuts, calibration-ready/done bits, VCO stabilization and clock-enable timing thresholds, coarse-tune values, skip-calibration controls, and spread-spectrum phase/frequency parameters.
- RX adaptation state includes enable bits, fast FSM phase flags, AON adaptation values, slicer controls, and adaptation-done/status fields.
- Interrupt state uses separate event, clear, and mask registers for RX reset, RX request, rate, pstate, adaptation request, and adaptation disable events.

Reserved fields are explicitly named and masked throughout. Consumers should preserve reserved bits when updating partial fields unless the hardware programming model explicitly says otherwise.

## Dependencies

Visible dependencies are structural rather than include-level:

- The macro names depend on the register address/name definitions elsewhere in the NBIO 6.1 generated ASIC headers. This file gives field positions only; it does not define MMIO addresses or accessors.
- The DWC E12MP PHY blocks depend on Synopsys DesignWare PHY naming conventions. Fields describe PCS/PMA, MPLL, SSC, AON, FSM, RTUNE, and RX adaptation concepts that must match the corresponding hardware programming guide.
- Driver code must pair these constants with DRM/AMD register read-modify-write helpers or generated `RREG`/`WREG` style macros. This chunk does not define any helper for applying a mask or shift.
- The `KPFIFO1` and `KPNP_SNPS1` blocks switch to 32-bit field layouts, so consumers must not assume the 16-bit DWC field width used by most surrounding `DWC_E12MP_PHY_*` registers.

## Risks

- The chunk boundary splits logical register families. It begins at `RAWCMNX_DIG_MEM_CMN5_B4_R27`, so earlier `CMN5_B4_R0` through `R26` fields are outside this report. It ends after only the first mask for `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT`; the remaining fields for that status register are likely in the next chunk.
- Because the file is generated and repetitive, small generation errors in a bit offset or mask can be hard to spot by review. A wrong mask would silently corrupt MMIO field programming or decode the wrong status bit.
- Many registers have value/enable override pairs. Setting a value field without the matching override-enable bit may have no effect; setting override-enable bits without matching value bits can force unintended PHY behavior.
- Reserved masks cover large portions of many registers. Direct writes using these masks without preserving existing reserved bits may violate hardware programming requirements.
- The DWC PHY blocks use dense 16-bit layouts, while KPFIFO/KPNP use 32-bit layouts. Generic helper code that truncates masks or assumes `u16`-sized fields would break the KPFIFO/KPNP registers.
- IRQ clear registers are separate from IRQ status and mask registers. Treating `*_IRQ_CLR` as a normal status bit could acknowledge or clear hardware events unexpectedly.
- PLL calibration and timing threshold fields affect link bring-up and clock stability. Incorrect programming can cause hangs, link training failures, or unstable PHY operation.

## Unresolved Cross-Chunk References

- Previous chunk: the current line range starts in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B4_*`; earlier rows `B4_R0` through `B4_R26` are outside this chunk and must be merged with this range for a complete common memory-bank view.
- Previous chunks likely define the beginning of `DWC_E12MP_PHY_X4_NS_X4_1` address blocks and may include the corresponding register address macros or earlier field groups for the same PHY instance.
- Next chunk: `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT` is cut off at line 86535 after `FSM_STATE_MASK`. The remaining status masks for `MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane flags, clocks, calibration, reset, analog enable, and reserved bit are expected immediately after the chunk boundary.
- Next chunks should continue the `X4_2_SUP_DIG` supervisor definitions and may add the rest of MPLLB timing, coarse tune, SSC, and lane-level definitions for the second PHY x4 instance.
- The companion register-address header is not visible in this chunk, so final merged research should tie these field macros to address macros and concrete consumers elsewhere in the AMD DRM driver.
