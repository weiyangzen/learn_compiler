# Chunk Research: chunk_ac86db6bb5ed_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 9585-11944

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header slice. It contains C preprocessor `#define` constants only: bit-field `__SHIFT` values and corresponding `_MASK` values for DPCS CR0 lane registers. There are no functions, structs, enums, runtime statements, local variables, or preprocessor conditionals in this line range.

The range starts in the middle of `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` definitions, after that register's comment and first field are already outside the chunk. It then completes the tail of lane 1 analog TX/RX definitions, covers most of lane 2 digital and analog shift/mask definitions, and ends in the middle of `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` after only its first five `__SHIFT` definitions.

Within the requested range there are 2,142 macro definitions and 218 visible register comment anchors. The surface is mostly lane 2: 193 visible anchors are `LANE2`, while 25 are the lane 1 analog tail. By macro namespace, the range contains both digital (`DIG`, 1,600 macro definitions) and analog (`ANA`, 542 macro definitions) register fields.

## APIs And Register Surface

The exported API is macro-only. Each visible field is exposed through generated tokens of these forms:

- `DPCSSYS_CR0_<LANE>_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR0_<LANE>_<REGISTER>__<FIELD>_MASK`

These macros are intended for AMDGPU register helpers and generated register tables that combine a register address from companion offset headers with a field shift/mask from this header.

Major visible register surfaces:

- Lines 9585-9892: tail of `LANE1` analog TX/RX definitions. This includes TX DCC control, termination code and termination clock/control overrides, TX clock override, TX misc/reserved fields, RX clock/CDR/deserializer/slicer/power/squelch/calibration/ATB measurement fields, and RX reserved fields.
- Lines 9893-10364: `LANE2_DIG_ASIC_*` definitions. These expose ASIC-facing lane override input/output and normal ASIC input/output fields for TX, RX, RX EQ, RX CDR/VCO, lane-level signals, OCLA, and extra override output groups.
- Lines 10365-10551: `LANE2_DIG_TX_*` definitions. These include TX power-state programming (`P0`, `P0S`, `P1`, `P2`), TX power-up timing, DCC CR-bank address/data windows, DCC DAC control/range/select/ack/address fields, clock alignment control, and TX LBERT control.
- Lines 10552-10866: `LANE2_DIG_RX_*` power, VCO calibration, alignment, LBERT, CDR, DPLL frequency, and DPLL frequency-bound definitions.
- Lines 10867-11108: `LANE2_DIG_RX_ADPTCTL_*` definitions. These configure and report RX adaptation for ATT, VGA, CTLE, DFE taps, slicer offsets, error levels, adaptation reset, DAC control selection, and adaptation CR-bank address/data windows.
- Lines 11109-11265: `LANE2_DIG_RX_STAT_*` definitions. These define RX statistic/match/load/mask/control/sample-count/stat-count/calibration-comparator/stop fields.
- Lines 11266-11282: `LANE2_DIG_MPHY_*` definitions for RX PWM, low-speed termination, and analog PWM clock-stable count.
- Lines 11283-11663: `LANE2_DIG_ANA_*` definitions. These are digital-to-analog override/status surfaces for TX override outputs, TX termination/equalization/DCC outputs, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/phase/signal-change controls, analog status, RX termination, MPHY, signal-detect, and secondary TX override outputs.
- Lines 11664-11944: `LANE2_ANA_*` definitions. These expose direct analog TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, TX clock/misc/reserved, RX clock/CDR/slicer, and the beginning of RX power-control fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated register grouping:

1. A register comment names the hardware register.
2. One or more `__SHIFT` macros define bit positions for fields in that register.
3. Matching `_MASK` macros define the bit masks for those fields.
4. The next register comment starts the next group.

Runtime flow is external. Driver code includes this header, selects a register offset from a matching `*_offset.h` file, and uses these shift/mask macros in read/modify/write helpers. Hardware side effects are determined by the target DPCS register, not by this header. Fields named `*_ack`, `*_status`, `*_reset`, `*_ovrd`, `*_en`, `*_pstate`, and indexed CR-bank address/data pairs are especially dependent on downstream access ordering and hardware semantics.

## State Model

This chunk describes hardware-visible state layout rather than software-owned state.

The lane 1 tail models analog PHY state for TX DCC/termination/clocking, TX misc/reserved bits, RX clock/CDR/slicer/power/squelch/calibration, and analog test bus measurement controls. Because the lane 1 `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` block begins before line 9585, this chunk does not contain a complete local view of that register.

The lane 2 digital ASIC groups model the boundary between digital lane logic and analog/ASIC-facing control signals. Many fields are explicit override/data pairs, such as `ovrd_*` plus `*_reg` or `*_en` fields. Correct state programming usually requires enabling the override bit and programming the paired data bit or multi-bit value consistently.

The lane 2 TX and RX power/control groups model power-state sequencing, power-up timers, CDR/DPLL/VCO calibration, RX adaptation, built-in link test/error reporting, RX statistic collection, and MPHY low-speed/PWM controls. Several groups are status-oriented, while others are timing or sequencing controls.

The lane 2 digital-to-analog and direct analog groups model the analog PHY state that ultimately drives or observes TX/RX circuitry: TX power, EQ, termination, DCC DAC, ATB measurement, RX AFE/CTLE/VGA/DFE/slicer, signal-detect, CDR/deserializer, VCO, calibration, scope, and phase-adjust controls.

Reserved and `NC*` fields are part of the generated bit layout. They should not be treated as free software state without hardware documentation.

## Dependencies

Direct dependencies are preprocessor-level and external to this chunk:

- Companion generated DPCS 4.2.2 offset headers provide the register addresses corresponding to these field masks/shifts.
- AMDGPU/DC register access macros and helper APIs consume the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` pairs when packing, masking, updating, or extracting hardware fields.
- Generated register naming must stay synchronized with the ASIC register database and any tables that use token concatenation or exact macro names.
- Hardware documentation or generated metadata outside this file is required for reset values, access permissions, read/write side effects, legal enum values, timing requirements, and whether a field is status-only, write-one-to-clear, latched, indexed, or self-clearing.
- Neighbor chunks provide the incomplete register groups at both boundaries: the beginning of `LANE1_ANA_TX_DCC_CTRL1` before this range and the remaining `LANE2_ANA_RX_PWR_CTRL2` fields after this range.

## Risks And Fragility

- Boundary incompleteness is material. The chunk starts after the `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1__NC0__SHIFT` and register comment, and it ends before `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` masks and later fields. Local shift/mask counts differ because both boundary registers are partial.
- The header is generated and highly repetitive. Manual edits to spelling, lane numbers, field names, or suffixes can break downstream token-concatenation users even if the numeric mask still appears plausible.
- Lane 2 repeats many patterns already present for lane 0/lane 1 in other chunks. Copying code between lanes without changing every `LANE*` token can target the wrong PHY lane.
- Override programming is easy to misuse. Many `ovrd_*` fields only select software-controlled values; the paired `*_reg`, `*_en`, `*_sel`, or value field must be programmed consistently for the override to have the intended effect.
- Indexed CR-bank address/data definitions (`DCC_CR_BANK_ADDR`/`DATA`, adaptation `CR_BANK_ADDR`/`DATA`) imply ordering requirements not represented by masks alone.
- Status and acknowledge-looking fields (`*_ACK`, `*_STATUS`, statistic counters, LBERT errors, VCO status, adaptation status) may have read-clear, write-one-clear, or latch behavior that cannot be inferred from the macro names.
- Reserved and `NC*` masks are visible and numerically valid, but writing them can be unsafe on hardware revisions where reserved bits have undocumented behavior.
- The macros use `L`-suffixed constants and mostly sub-32-bit masks. Consumers must still use the register helper types expected by AMDGPU; ad hoc casts or signed arithmetic can create subtle packing bugs.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, including its register comment and `NC0` shift definition, is outside this range.
- Previous chunks: earlier lane 1 analog and digital definitions are needed to understand the full lane 1 register layout and to compare repeated lane patterns.
- Next chunk: `DPCSSYS_CR0_LANE2_ANA_RX_PWR_CTRL2` continues after line 11944 with the remaining shift definitions and all masks, followed by later lane 2 analog RX registers.
- Companion offset/default headers are needed to map these field definitions to register addresses, base indices, and reset values.
- Runtime driver call sites are outside this header. The final per-file report should connect these macros to the AMDGPU/DC DPCS register tables and helper macros that perform actual MMIO reads/writes.
