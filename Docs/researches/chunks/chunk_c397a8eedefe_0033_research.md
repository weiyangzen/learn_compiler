# Chunk Research: chunk_c397a8eedefe_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 77855-80295

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register shift/mask header slice. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, executable statements, or local storage.

The requested range contains 2,152 visible `#define` directives and 287 visible comment lines. It starts inside `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`, after that register heading and the `ERR_SLE_ADPT_INIT__SHIFT` line have already appeared before line 77855. It then covers:

- The remainder of the `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL` adaptation-control/status field macros, including reset bits, ATT/VGA/CTLE/DFE status codes, slicer/VDAC offsets, DAC selector fields, and the CR bank address/data pair.
- `DPCSSYS_CR3_LANEX_DIG_RX_STAT` match, counter, sample, statistic-control, and stop fields.
- CR3 lane analog/PHY-facing digital override/status blocks for MPHY RX, analog TX/RX controls, termination, equalization, VCO, calibration, signal detect, DCC, and miscellaneous TX/RX lane controls.
- CR3 raw-lane PCS/PMA/FSM/IRQ/TX/RX control and ATE override blocks for lane command/status handshakes, loopback, power/rate/width/P-state, adaptation, calibration, and interrupt fields.
- A transition at line 79901 to `addressBlock: dpcssys_cr4_rdpcstxcrind`, followed by CR4 supervisor digital ID, reference-clock, MPLLA/MPLLB override, spread-spectrum, charge-pump, prescaler, level, debug, and ASIC input field macros.

The chunk ends inside `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`, after only `MPLLB_SSC_EN`, `MPLLB_SSC_UP_SPREAD`, and `MPLLB_PMIX_EN` shift macros are visible. Both the first and last register groups are split across chunk boundaries.

## APIs And Data Defined

The public API is the generated macro naming contract for DPCS register bitfields:

- `DPCSSYS_CR3_*__*__SHIFT` and `DPCSSYS_CR4_*__*__SHIFT` constants define bit offsets.
- Matching `DPCSSYS_CR3_*__*_MASK` and `DPCSSYS_CR4_*__*_MASK` constants define already-positioned masks.
- `//DPCSSYS_*` comments group macros by hardware register, and `// addressBlock: ...` comments identify generated register address blocks, but these comments are not C symbols.

Most visible fields are 16-bit register fields with `L`-suffixed masks. Full-width payload fields use `0xFFFFL`; byte fields commonly use `0x00FFL` or `0xFF00L`; enable/status bits use one-bit masks; and generated `RESERVED_*` masks identify unused or reserved bit ranges. Consumers must combine these field macros with register offset/base-index symbols from `dpcs_4_2_3_offset.h`, such as `regDPCSSYS_CR3_DPCSSYS_CR_ADDR` for the indirect CR address space and the generated `DPCSSYS_CR3_*`/`DPCSSYS_CR4_*` register offsets elsewhere in that file.

Visible CR3 lane APIs include:

- RX adaptation controls/status: reset selection for ATT/VGA/CTLE/TAP1 adaptation; ATT, VGA, CTLE, and DFE TAP1-5 adaptation result codes; ASM1 done flags; DFE data/error even/odd VDAC offsets; slicer controls and levels; ASM1 reset; DAC selector fields; and CR-bank address/data accessors.
- RX statistics and pattern matching: load/start, data mask, pattern A/B masks and values, correlation/statistic source selectors, sample/count enables, count outputs 0-6, valid-loss/status controls, calibration compare clock control, and statistic stop.
- Digital-to-analog override/status fields: TX clock/data/refgen/reset/serial/rate/div4/RX-detect enables, TX termination and EQ controls, RX data-rate/word-clock/DFE/adaptation controls, RX power/VCO/calibration/AFE/scope/slicer controls, analog status readback, MPHY PWM/squelch, signal-detect, TX DCC DAC, TX power/misc/ATB, and RX clock/CDR/power/squelch/calibration/ATB fields.
- Raw-lane PCS/PMA/FSM/IRQ/TX/RX control fields: TX/RX override in/out words, PCS in/out handshakes, RX adaptation ACK/FOM and directed TX pre/main/post values, lane number/reserved words, ATE override fields, EQ delta/IQ, termination controls, RX phase-2 calibration, FSM override/status/fast-step controls, calibration status, fast flags, IRQ status/clear/mask families, PMA interface overrides, TX/RX FSM controls, OCLA/UPCS gates, and continuous calibration/adaptation status.

Visible CR4 supervisor APIs include:

- IDCODE low/high full-register data fields.
- Reference clock override fields for clock enable/source/range, bandgap enable, HDMI mode, and pre-high-power override.
- MPLLA/MPLLB divide-clock and HDMI-clock override fields.
- MPLLA/MPLLB override and ASIC-input fields for enable, div5 clock, TX clock divider, multiplier, V2I, standby, VCO frequency, calibration force, fractional-N enable/configuration, clock sync, SSC enable/up-spread/PMIX/word-div2, SSC peak/stepsize split fields, fractional quotient/remainder/denominator, and charge-pump proportional/integral controls including gain-scheduled override fields.
- Supervisor-level controls for prescaler override, RTUNE request/ack, calibration code, alternate reference-clock low-power selection, DCO range/finetune, MPLL reference dividers, clock detection, MPLLA/MPLLB/bandgap state override outputs, RX VREF, TX VBOOST, debug bus selection, and reference DCO clock selection.

## Control Flow

There is no runtime control flow in this chunk. The declaration order mirrors the generated hardware register database:

1. Finish a CR3 lane RX adaptation configuration register that began before the chunk.
2. Emit CR3 lane RX adaptation, statistic, MPHY, analog TX/RX, and analog status field constants.
3. Emit CR3 raw-lane PCS, PMA, FSM, IRQ, TX control, RX control, and ATE field constants.
4. Switch to the CR4 supervisor indirect address block.
5. Emit CR4 supervisor ID/refclk/MPLL/SSC/prescaler/level/debug/ASIC-input field constants until the chunk stops mid-register.

Runtime behavior occurs only in driver code that includes this header and performs MMIO or indirect CR register reads/writes. Typical consumers use AMD display register helper macros or token-pasting helpers to combine a register offset, a field mask, and a field shift in read/modify/write operations.

## State And Invariants

The state represented here is hardware register layout, not software-owned mutable state. Important invariants visible in this chunk:

- Complete field definitions should have coherent shift/mask pairs. For example, a one-bit field at shift `0xa` should pair with a `0x0400L`-style mask, and a 16-bit payload should pair with `0xFFFFL`.
- Reserved fields are explicitly named and masked. Register update code should normally preserve those bits unless hardware documentation says otherwise.
- Override registers frequently pair value fields with enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`, or a data/control field plus `*_OVRD_EN`. Software must treat those as paired hardware contracts.
- Status, done, ACK, IRQ, calibration-result, and valid/readback fields represent hardware-observed state. Their write semantics are not described by this header.
- Split high/low values, such as SSC peak/stepsize fields and pattern/data-mask fragments, depend on consumers assembling or disassembling multi-register values consistently.
- The CR3 raw-lane and CR4 supervisor register families are independent hardware namespaces even though they share generated field naming conventions.
- The chunk's first and last register groups are incomplete, so local validation cannot prove those groups have complete shift/mask coverage.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; this chunk does not define MMIO addresses by itself.
- The visible direct in-tree consumer is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- Register access depends on AMDGPU/DC display register helper macros outside this generated header. Those helpers determine read/modify/write behavior and any write-one-to-clear or read-only treatment.
- Sibling generated headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_offset.h`, and DCN register headers provide consistency references and address-level context, but the DPCS 4.2.3 generated database is authoritative for these macro names and bit encodings.

## Risks

- The chunk starts mid-register at `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9`; the heading and first shift macro are outside the requested range. A parser that treats line 77855 as a fresh register start will lose context for `ERR_SLE_ADPT_INIT`.
- The chunk ends mid-register at `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2`; masks and remaining shift macros for that register are outside the requested range.
- A wrong shift or mask can compile cleanly while corrupting adjacent hardware bits, including reserved bits, IRQ masks, PLL controls, calibration fields, or override enables.
- Generated spelling is part of the API. Tokens such as `ASM1_DON`, `TRESH`, `PTTRN`, and `OVRD` should not be manually normalized unless all generated headers and consumers are regenerated together.
- The many repeated value/enable override pairs are easy to misuse. Enabling an override with a stale value, or writing only the value without enabling the override, can produce confusing PHY, lane-training, clocking, or diagnostic behavior.
- These are untyped preprocessor constants. The compiler cannot prevent combining a CR3 raw-lane shift with a CR4 supervisor mask, or using a field from one register family against another register offset.
- The raw-lane, analog, PLL, and calibration fields encode hardware-specific values whose legal ranges and side effects are not described in this header.
- Because this file is generated, manual edits risk being overwritten and can diverge from matching offset headers or sibling IP-version headers.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_9` is before line 77855, including its comment heading and `ERR_SLE_ADPT_INIT__SHIFT`.
- Earlier CR3 lane RX adaptation configuration registers, including `ADPT_CFG_0..8`, are outside this chunk and provide context for the adaptation-control sequence.
- The remainder of `DPCSSYS_CR4_SUP_DIG_MPLLB_ASIC_IN_2` continues after line 80295, including additional shift fields and the corresponding masks.
- Later CR4 supervisor ASIC-input blocks, including subsequent MPLLB SSC split fields and div/HDMI clock ASIC-input registers, are outside this chunk.
- Address-level register definitions for visible fields are in `dpcs_4_2_3_offset.h`, not in this shift/mask slice.
- The semantic meaning of adaptation codes, DFE/CTLE/VGA/ATT levels, P-states, lane modes, MPLL encodings, SSC values, charge-pump values, DCC banks, signal-detect thresholds, and MPHY controls comes from AMD hardware documentation and driver call sites outside this generated header.
