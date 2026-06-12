# Chunk Research: chunk_4bf177adb457_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 102540-103633

## Scope

This chunk is the final slice of the generated DPCS 4.2.2 shift/mask header. It defines C preprocessor constants for DPCSSYS CR4 raw-lane digital PCS, FSM, IRQ, PMA, TX/RX control, ATE override, master MPLL loop, and two RDPCSPIPE PHY control bitfields.

The range is data-only header content. It contains no functions, structs, enums, executable statements, branches, loops, or storage definitions. The visible content consists of 961 `#define` lines: 475 `__SHIFT` constants and 486 `_MASK` constants. The mismatch is caused by the chunk starting inside `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, where earlier shift macros are outside the requested range. The chunk ends at the file-level `#endif`.

## APIs And Data Defined

- The public API surface is generated macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these with matching register-offset macros to build MMIO field reads and writes.
- The first visible register is partial: `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` exposes the final `TX_ASYNC_EN_OVR_EN__SHIFT` plus masks for `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, `OVRD_EN`, master MPLL state override controls, and TX async enable override controls.
- PCS transfer/override groups cover TX and RX request/reset handshakes, power state, low-power detect, width/rate, MPLL selection/enables, DETRX, VBOOST, IBOOST, beacon enable, RX adaptation request/continuous/off-cancellation controls, CDR VCO/ref load overrides, adaptation acknowledgement/FOM, RX TXPRE/TXMAIN/TXPOST direction fields, lane number, RX valid, and loopback/data/async override fields.
- ATE-facing PCS override groups mirror many normal PCS fields with ATE-specific names: RX/TX rate, width, pstate, LPD, reset/request, LOS/LFPS threshold controls, adaptation controls, TX beacon, IBOOST, TX2RX/RX2TX loopback, async data, and VCO/ref load override fields.
- FSM groups define override control, memory address/status monitors, fast-path RX/TX calibration control bits, continuous adaptation/calibration controls, master/common calibration status, lock bits, TX DCC flags/status, OCLA probe selection, TX EQ update flag, RCAL status, and RX IQ phase offset.
- IRQ groups define per-event IRQ status and clear bits for RX reset/request/rate/pstate/adapt request/adapt disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX2TX serial loopback, DCC on-demand, TX reset, and TX request. `IRQ_MASK` and `IRQ_MASK_2` define the corresponding mask bits.
- PMA transfer/override groups define lane and supervisor override handshakes, TX/RX PMA request/reset/ack/status, beacon and async drive controls, data enable overrides, serial loopback, clock sync, RX adaptation start/done, RTUNE control, MPHY enable/reset/APB request/ack, and RX LOS/lane enable signals.
- TX/RX control groups define FSM control, clock-ready/clock-enable controls, TX DCC continuous status, RX LOS mask, RX data-enable override counters, off-cancellation/adaptation continuous status, and OCLA/UPCS OCLA probe fields.
- The final RDPCSPIPE block defines `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` fields for `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`. A visible comment marks this as a hack because RDPCSPIPE has only two instances and includes a TODO to verify whether it still applies to DCN315.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in compile-time construction of register operations elsewhere in the AMDGPU display stack.

The typical consuming flow is:

1. DPCS 4.2.2 code includes this shift/mask header together with `dpcs_4_2_2_offset.h`.
2. Register helper macros token-paste a register name and field name into the generated `__SHIFT` and `_MASK` symbols.
3. Read-modify-write helpers use the mask to clear or isolate a field and the shift to position the value.
4. Hardware behavior changes only when external driver code writes the corresponding MMIO register; this chunk supplies the bit layout.

Incorrect constants here can redirect later driver control flow indirectly. For example, an incorrect IRQ clear mask could fail to clear a PHY event, and an incorrect override-enable mask could make software drive or release a lane signal unexpectedly.

## State And Data Effects

- This chunk declares no mutable C state and performs no reads or writes.
- The macros describe hardware state layout for CR4 raw-lane PCS/FSM/IRQ/PMA/TX/RX control and RDPCSPIPE PHY control registers.
- PCS and PMA fields can affect lane reset/request handshakes, width/rate and power-state programming, PLL/MPLL state, data enable, beacon/async drive paths, loopback, RX adaptation, CDR load values, LOS/LFPS thresholds, and RX-valid reporting when consumed by register writers.
- FSM and fast-calibration fields can affect PHY bring-up and calibration/adaptation sequencing. The visible names cover startup calibration, RX adaptation, AFE/DFE/IQ/reference-level/VCO calibration, continuous calibration/adaptation, TX common mode/RX detect, and TX/RX DCC status.
- IRQ fields represent status, clear, and mask state. Consumers must distinguish `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` register families because identical event names have different semantics depending on the register.
- Reserved fields are explicitly exposed as masks. Generic register writers should preserve them unless a hardware sequence intentionally writes a full register value.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it provides the register addresses or indices that pair with these field masks.
- Consumers depend on AMDGPU/DC register helper macros such as `REG_GET`, `REG_SET`, and token-pasting field-list macros that are outside this chunk.
- RDPCSPIPE DP Alt Mode fields are used by link encoder code through generated field lists. Search results show related consumers in DCN link encoder paths such as `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.c` and HPO link encoder code, where `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_PHY_DPALT_DISABLE_ACK`, and `RDPCS_PHY_DPALT_DP4` are read.
- Related generated DPCS revisions in the same directory, including `dpcs_4_2_3_sh_mask.h`, expose homologous register families. They are useful for comparison but are separate ASIC/IP contracts and should not be substituted without checking the matching offset and mask headers.

## Risks And Invariants

- The main invariant is fidelity to the ASIC register database. Any hand edit to a shift or mask can silently corrupt MMIO field access while still compiling.
- Field masks must match their shifts and widths. Common visible patterns are single-bit masks, 2-bit rate/width/pstate fields, 3-bit LOS thresholds, 4-bit IBOOST values, 7-bit REF load values, 13-bit VCO load values, and 16-bit reserved/data/status fields.
- Most field families have both `__SHIFT` and `_MASK` macros. This cannot be fully validated inside this chunk for `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` because the range starts mid-register.
- Override registers pair value fields with enable fields. Setting only one side can make software state look valid while the hardware still follows the normal path, or force a stale value when the enable bit is asserted.
- IRQ status/clear/mask register names differ only by suffix. Copying the wrong macro into a field table can invert interrupt behavior or prevent event acknowledgement.
- Fast calibration and skip/status bits are high risk because they can alter PHY startup, continuous adaptation, and calibration sequencing.
- The RDPCSPIPE section has an explicit generator-local warning: only two RDPCSPIPE instances are present, and the comment says to verify applicability to DCN315. That note is part of the visible contract and should be preserved until validated against the relevant hardware register database.
- Since this is generated content, naming regularity is significant. Token-pasting consumers may rely on exact prefixes such as `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_`, `DPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_`, and `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6`.

## Unresolved Cross-Chunk References

- Lines before 102540 contain the beginning of `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, including its comment and most `__SHIFT` definitions. This chunk starts at `TX_ASYNC_EN_OVR_EN__SHIFT`, so the full field list for that register is cross-chunk.
- The include guard, license, and all earlier DPCS 4.2.2 register families are outside this range.
- Absolute MMIO addresses and instance layout are outside this chunk in `dpcs_4_2_2_offset.h`.
- The generated register helper tables and all call sites that actually program these fields are outside this chunk.
- The hardware register database or generator that produced the file is not present here, so reserved ranges, the DCN315 TODO, and RAWLANEX/RDPCSPIPE instance assumptions cannot be independently verified from this chunk alone.
