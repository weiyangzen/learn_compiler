# Chunk Research: chunk_a5668f8f93f8_0066

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 158888-161282

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register shift/mask header segment. It contains only preprocessor definitions for `C20_PHY_CR3_*` register fields: every visible register field is exported as a `__SHIFT` macro and, where included in the range, a matching `_MASK` macro. There are no functions, structs, enums, includes, or executable control flow in this range.

The covered register namespace starts with common always-on PHY control/status fields (`C20_PHY_CR3_RAWCMN_DIG_AON_*`), then moves through lane 0 digital ASIC TX/RX overrides, TX and RX power-control states, clock/DCC/LBERT/statistics blocks, TX analog cross-front-end control/status/register fields, RX VCO/CDR/DPLL/adaptation/status fields, and the start of RX analog cross-front-end override output fields. The range starts at a complete `C20_PHY_CR3_RAWCMN_DIG_AON_APB_CFG_0` block and ends inside `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_CTL_OVRD_OUT`.

## APIs

- Public API surface is the macro naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers combine these constants with register read/modify/write helpers elsewhere in the AMDGPU/DCN driver tree.
- Common always-on macros cover APB timeout/arbitration controls, supervisor status bits, MPLL context restore control, metadata/SRAM recovery address fields, and power/clock/firmware request status bits.
- Lane-level ASIC TX override/input/output macros expose controls for loopback, transceiver mode, clock-ready/reset/invert/data-enable/request/LPD/P-state overrides, rate/width/MPLL selection, RX detect, flyover enable, beacon/vboost/iboost, equalization cursors, DCC, FIFO, lane deskew, KR driver enable, and TX status outputs.
- TX power-control macros define the bit layouts for `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`, plus staged TX power-up timing registers and TX control/status fields. The repeated P-state blocks encode analog reference generation, VCM hold, clocks, reset, serialization, data enable, RX-detect allowance, vboost allowance, DCC, regulator bleeders, and word clock enable.
- TX diagnostic and analog-interface macros include TX DCC offset/status fields, statistic load/control/sample/count fields, clock alignment controls/status, LBERT control/pattern fields, FIFO controls, TX analog override outputs, TX termination code overrides, TX analog DCC enable/config/calibration controls, TX equalization override/status fields, and TX analog CREG fields.
- Lane-level ASIC RX macros mirror the TX side for RX override/input/output surfaces: reset/invert/data-enable/request/standby/P-state/rate/width/MPLL/termination, electrical-idle/PCS detection, VCO and CDR/VCO controls, equalization/tap controls, VGA/DFE/CTLE controls, and RX ASIC status outputs.
- RX power, calibration, and adaptation macros define bit layouts for `RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, RX power-up timers, RX control/status, VCO calibration controls/timers/status, LBERT error/control, CDR controls/status, DPLL frequency/bounds, adaptation configuration registers, adaptation reset/status registers, DFE/slicer offsets, DCC offsets, fast flags, SSM configuration, and final SSM code.
- RX statistic and IQC macros expose pattern/mask registers, statistic/correlation controls, sample/count registers, statistic stop/shadow/extended-load fields, and IQC reset/config/status fields.

## Control Flow

- There is no runtime control flow in this chunk. The effective "flow" is compile-time substitution: source files include this header, select a `REGISTER__FIELD__SHIFT` and `_MASK` pair, and use those constants to encode or decode hardware register fields.
- Register blocks are laid out sequentially in hardware-register order. Within each block, all `__SHIFT` definitions precede the corresponding `_MASK` definitions, making each register's bitfield map self-contained when the whole block is present.
- Repeated families encode hardware state-machine phases rather than C branches. Examples include TX/RX P-state families (`P0`, `P0S`, `P1`, `P2`), TX/RX power-up timer sequences, RX VCO calibration timers/status, RX adaptation configuration stages, and statistic counters.
- Override fields generally follow a value/enable pairing pattern, such as `*_OVRD_VAL` with `*_OVRD_EN`, where the enable bit determines whether the explicit value field should override hardware/firmware-derived behavior. The actual sequencing and side effects are implemented by hardware and by driver code outside this header.

## State and Invariants

- The macros describe 16-bit register fields. Most masks are `0x....L`, often using reserved-field masks such as `RESERVED_15_13_MASK` or `RESERVED_15_9_MASK` to account for unused bits.
- For every complete register block in the range, bitfield masks align with their shifts and cover the documented field widths. Single-bit fields use one-bit masks; multi-bit fields use contiguous masks such as `0x001CL`, `0x03FFL`, `0x3C00L`, or `0x7FFFL`.
- The chunk models several state surfaces: common always-on PHY state, TX/RX override state, TX/RX P-state programming, power-up timer values, DCC calibration/offset state, link-test/statistic counters, RX VCO/CDR/DPLL state, RX adaptation state, equalization/DFE/CTLE state, and analog cross-front-end control/status.
- Reserved fields are still exported as macros. Callers should treat those masks as documentation of unused/implementation-defined bits, not as an invitation to write arbitrary values.
- Many fields are hardware control or status bits whose correct values depend on PHY firmware, power sequencing, clock availability, link rate/width, and analog calibration state outside this header.

## Dependencies

- This header fragment depends on the surrounding generated `dcn_3_2_0_sh_mask.h` file for include guards and adjacent register blocks.
- Consumers normally need matching address/offset/register-name definitions from companion generated ASIC headers in the same `asic_reg/dcn` area, because this chunk only provides field shifts and masks, not register addresses.
- Driver-side access depends on AMDGPU/DCN register helper macros/functions that know how to apply these constants in read/modify/write operations. Those helpers are outside this chunk.
- Hardware semantics depend on DCN 3.2.0 C20 PHY CR3 lane/common register definitions. Field names indicate PHY firmware, APB, PMA/PCS power, MPLL, TX/RX analog, VCO/CDR/DPLL, adaptation, DFE, CTLE, LBERT, and statistic-counter subsystems, but the behavioral contract is defined by the ASIC register specification and hardware.

## Risks

- This file is generated hardware metadata. Manual edits can silently corrupt register programming if a shift or mask no longer matches the ASIC specification.
- The line range ends mid-register for `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_CTL_OVRD_OUT`: only the shifts and the first two mask definitions are visible in this chunk. A consumer or merged report must use the following chunk for the remaining masks.
- Because override fields can force reset, clock, power, rate, equalization, DCC, VCO/CDR, and analog behavior, incorrect use by caller code can produce PHY bring-up failures, link instability, or calibration errors. This chunk cannot identify which callers are allowed to write each field.
- Reserved masks consume many high bits. Code that writes raw register values instead of read/modify/write with masks risks clobbering reserved hardware state.
- Similar repeated register families (`TX_PSTATE_*`, `RX_PSTATE_*`, `*_OVRD_IN_*`, `*_ASIC_IN_*`, `ADPT_CFG_*`, `STAT_CNT_*`) are easy to confuse in reviews because names differ by small suffixes while controlling different hardware paths.
- Width-sensitive fields such as timeout values, P-state fields, cursor values, DCC offsets, VCO calibration controls, statistic counters, and adaptation timers require callers to pre-shift and range-limit values correctly. The macros do not enforce value bounds.

## Unresolved Cross-Chunk References

- The preceding chunk contains prior `C20_PHY_CR3_RAWCMN_DIG_AON_*` supervisor control blocks, including `SUP_CTL_0` and `SUP_CTL_1`, that contextualize the common always-on state before `APB_CFG_0`.
- The following chunk must complete `C20_PHY_CR3_LANE0_DIG_ANA_XF_RX_CTL_OVRD_OUT` masks after line 161282 and likely continues the RX analog cross-front-end register family.
- Register addresses, access permissions, reset defaults, and read/write side effects are not present in this shift/mask chunk and must be resolved from companion generated headers and the AMDGPU/DCN code that uses these macros.
- The chunk names only lane 0 and CR3. Other chunks are needed to compare whether equivalent lane or CR instances have identical field layouts or instance-specific differences.
