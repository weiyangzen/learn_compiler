# Chunk Research: chunk_be6fd4aec907_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 4856-7302

## Scope

This chunk is a generated-style slice of the AMD DPCS 3.1.4 shift/mask header. It contains preprocessor constants for hardware register bitfields, not executable driver logic. The visible API is a large set of `#define` macros ending in `__SHIFT` or `_MASK`, grouped by register-name comments.

The range contains 2,143 `#define` lines: 1,073 shift macros and 1,070 mask macros. Most fields are 16-bit register fields with masks ending in `L`. The chunk starts inside the `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` register and ends inside the `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` register.

## APIs And Data Defined

The exported interface is the naming convention `DPCSSYS_CR0_<BLOCK>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<BLOCK>__<FIELD>_MASK`. Consumers use these constants with AMDGPU register helper macros to pack, mask, extract, or update individual DPCS register fields.

Major visible register families:

- `DPCSSYS_CR0_LANE2_*`: tail of lane 2 digital receive-stat counters, receive statistic match/control fields, MPHY receive controls, analog TX override and equalization controls, analog RX override/calibration/status controls, signal-detect and DCC DAC override fields, followed by lane 2 analog TX/RX register names with sparse bit definitions.
- `DPCSSYS_CR0_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing lane, TX, and RX override/input/output fields for power, clock, reset, data-rate, deemphasis, term-code, DCC, RX detect, and loopback-style handshakes.
- `DPCSSYS_CR0_LANE3_DIG_TX_PWRCTL_*`: lane 3 transmit power-state programming for P0, P0s, P1, and P2, plus TX power-up timing and DCC DAC bank/address/data/ack/range/select fields.
- `DPCSSYS_CR0_LANE3_DIG_TX_CLK_ALIGN_*`, `TX_LBERT_*`, and `RX_STAT_*`: lane 3 TX clock alignment, link BERT controls, receive statistic match/mask/sample/count/stop controls.
- `DPCSSYS_CR0_LANE3_DIG_ANA_*` and `DPCSSYS_CR0_LANE3_ANA_*`: lane 3 analog TX override, termination, equalization, status, DCC DAC override, and analog TX register-name placeholders with selected mask/shift fields.
- `DPCSSYS_CR0_RAWCMN_DIG_*`: common raw DPCS controls for MPLLA/MPLLB override, spread-spectrum override, lane FSM extension, common control, MPLL state, SRAM init, OCLA, supervisor analog override, firmware/PCS IDs, AON RTUNE values for RX/TXDN/TXUP lanes 0-7, SRAM bitline config, power-gating override, supervisor override, VREF statistics, resistance override, ASIC resistance input/output, ref range, and miscellaneous config.
- `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS transfer interface fields for TX/RX override inputs, PCS inputs/outputs, adaptation ack/FOM, TX pre/main/post direction, lane number, ATE override, RX EQ delta IQ, TX/RX termination control, RX EQ overrides, and RX phase-2 calibration.
- `DPCSSYS_CR0_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override, status/monitoring, fast RX/TX/SUP state flags, common calibration status, CR lock, TX DCC status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR0_RAWLANE0_DIG_IRQ_CTL_*`: raw lane 0 interrupt request, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_*`: beginning of raw lane 0 PMA transfer lane override input/output fields for MPLLA/MPLLB lane enables and lane override enable.

## Control Flow

There is no runtime control flow in this range. There are no functions, branches, loops, conditionals, structs, enums, or storage definitions. The only ordering is the generated register-map order:

1. Complete the currently open lane 2 receive-stat counter and continue through lane 2 digital/analog TX/RX controls.
2. Define lane 3 ASIC, TX power-control, TX clock/BERT, RX statistics, and analog TX-related fields.
3. Define raw common DPCS fields for PLLs, common control/state, AON calibration/tuning, power gating, supervisor, VREF, and resistance controls.
4. Define raw lane 0 PCS transfer-interface, FSM, IRQ, and early PMA transfer-interface fields.

Runtime sequencing, polling, delays, and lock ordering are supplied by driver code that includes this header and programs the corresponding registers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly describe mutable hardware state. When used by register access helpers, the fields control or observe:

- Per-lane RX statistic counters, pattern matchers, sample completion flags, and statistic stop/control bits.
- TX analog enable/reset/serial/data-rate controls, term-code overrides, equalization pre/post/main controls, and DCC DAC programming.
- RX analog data-rate, word clock, DFE/adaptation, AFE/CDR/deserializer power, VCO, calibration, DAC, CTLE, slicer, scope, IQ phase, and signal-detect controls/status.
- Lane 3 power-state and power-up timing state for transmit logic.
- Common MPLL and spread-spectrum behavior, common state tracking, SRAM initialization, power-gating overrides, and always-on tuning values.
- Raw lane 0 PCS/FSM/IRQ/PMA handshakes that bridge PCS, PMA, firmware/FSM, and interrupt-control logic.

Reserved-field macros are part of the state contract too: consumers should preserve reserved bits when performing read-modify-write updates unless a hardware specification says otherwise.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` is expected to provide the matching register address macros for the register names whose bitfields are defined here.
- AMDGPU DPCS/DPIO PHY programming code includes generated ASIC register headers and combines offset macros with these `__SHIFT` and `_MASK` macros through register read/write helper macros.
- The file-level include guard and license are outside this chunk but govern the complete header.
- The source of truth for these constants is the AMD hardware register database or silicon documentation used to generate the header; this chunk alone cannot validate that masks match hardware.
- The macro namespace is global after inclusion, so consumers depend on including the DPCS 3.1.4 header that matches the target ASIC generation and not mixing it with incompatible DPCS versions.

## Risks And Invariants

- Boundary risk: line 4856 starts after the comment for `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5`; tools reading only this chunk see the field macros but not the register-comment marker.
- Boundary risk: line 7302 includes only the first mask for `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`; the remaining masks for `LANE_MPLLB_EN_OUT`, `LANE_OVRD_EN`, and `RESERVED_15_3` are after the requested range.
- For each complete field, the `__SHIFT` and `_MASK` values must agree. A mismatch would silently corrupt bit packing or extraction in register helper code.
- Many registers include `*_OVRD_EN` or similar enable fields. Setting value bits without the corresponding override-enable bit may have no hardware effect; setting override-enable with stale value bits can force unexpected PHY behavior.
- Lane 2, lane 3, raw common, and raw lane 0 blocks are adjacent but not interchangeable. Copying a macro from the wrong lane/common namespace would target a similar-looking field in the wrong hardware instance.
- Repeated power-state, RX-stat, interrupt, and tuning registers have highly similar names and masks. Generation or manual edit errors are difficult to detect by inspection because most differences are numeric suffixes or lane prefixes.
- Common raw registers such as MPLL, power gating, supervisor override, VREF, and resistance/tuning fields can affect multiple lanes; incorrect masks may create wider display PHY failures than a single-lane field would.
- Interrupt request, clear, and mask registers use near-identical field names with different side effects in hardware. Consumers must use the matching register macro, not just the matching field bit.
- Reserved masks such as `RESERVED_15_*` should not be interpreted as writable feature bits by consumers.

## Unresolved Cross-Chunk References

- Earlier chunks contain the header guard, address-block comment, and the beginning of DPCS 3.1.4 register definitions.
- The `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` register comment is immediately before this chunk at line 4855.
- The first half of lane 2 register coverage, including earlier ASIC, TX power-control, RX statistic, and analog sections, is before this chunk.
- The rest of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` continues after line 7302, followed by more raw lane 0 PMA/supervisor and later file content.
- Matching offsets, base indices, and any register access tables are outside this shift/mask chunk, most likely in companion generated offset headers and consumer driver code.
- Actual hardware sequencing semantics for PLL, power, calibration, training, and interrupt fields are not encoded in this header; they must be resolved from later research on consumer code or hardware documentation.
