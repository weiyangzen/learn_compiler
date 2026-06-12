# Chunk Research: chunk_efdc223e6b86_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 7223-9584

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask header. It is preprocessor data only: there are no functions, structs, enums, conditionals, storage definitions, or executable C statements in the requested range.

The range contains 2,137 `#define` lines, split into 1,067 `__SHIFT` macros and 1,070 `_MASK` macros, plus 225 register-comment markers. The small excess of masks is caused by the chunk starting inside `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`, where several field shifts are immediately before line 7223 while their masks are visible here.

The visible register definitions cover the tail of lane 0 RX statistic/match control, the lane 0 digital and analog TX control/status tail, and most of lane 1 DPCS digital/analog control from ASIC override inputs through RX adaptation/statistics and analog RX/TX override/status groups. The chunk ends after the complete `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1` definition and before later lane 1 analog TX termination/clock/misc registers.

## APIs And Data Defined

The public API is the macro namespace consumed by AMD display register helpers:

- `DPCSSYS_CR0_LANE*_...__FIELD__SHIFT` gives the bit position of a field.
- `DPCSSYS_CR0_LANE*_...__FIELD_MASK` gives the field mask.
- The matching address macro is not in this file; consumers pair these names with `ixDPCSSYS_...` offsets from `dpcs_4_2_2_offset.h`.

Major visible register families:

- Lane 0 RX statistic block tail: `DIG_RX_STAT_MATCH_CTL1`, `STAT_CTL0/1/2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, `MATCH_CTL2` through `MATCH_CTL5`, and `STAT_STOP`. These define pattern matching, data masks, sample/stat counters, correlation/statistic source selection, valid-loss clear/control, clock enable, sample-count disable, and stop bits.
- Lane 0 digital analog TX override/status: `DIG_ANA_TX_OVRD_OUT`, TX termination code override and clock override, TX equalization override registers 0 through 5, `DIG_ANA_STATUS_0`, DCC DAC override registers, and secondary TX override controls. Fields include TX analog clock/data/refgen/word/MPLL enables, reset/serial enable, data rate, RX detect, override enable, EQ main/pre/post/pull controls, DCC calibration controls, fast start, loopback, and ACJTAG.
- Lane 0 analog TX low-level controls: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1/2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1/2/3`, and reserved registers. These expose ATB measurement selects, loopback/power/clock/data override bits, DCC DAC controls, termination-code update/reset override bits, vreg/peaking/slew options, and reserved/non-connected fields.
- Lane 1 digital ASIC override and observation blocks: `DIG_ASIC_LANE_OVRD_IN`, TX/RX override inputs and outputs, RX EQ override registers, ASIC input/output readbacks, RX CDR/VCO ASIC input readbacks, added RX/TX override registers 5/6, OCLA clock/data enable, and repeater/master-lane synchronization fields.
- Lane 1 TX power/control and test blocks: TX p-state registers `P0`, `P0S`, `P1`, `P2`; TX power-up timing registers 0 through 5; DCC CR bank address/data and DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 1 RX power/control and clock recovery blocks: RX p-state registers `P0`, `P0S`, `P1`, `P2`; RX power-up timing registers; RX VCO calibration controls/timing/status; XAUI comma mask; RX LBERT control/error counter; CDR controls/status; DPLL frequency and frequency-bound registers.
- Lane 1 RX adaptation blocks: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/adaptation status registers for ATT/VGA/CTLE/DFE taps, even/odd DFE data/error VDAC offsets, slicer controls, error slicer level, adaptation reset, DAC control selects, and CR bank address/data.
- Lane 1 RX statistic block: load value, data mask, match controls, stat controls, sample/stat counters, calibration clock control, extended match masks/patterns, and stop control. This mirrors the lane 0 RX statistic block.
- Lane 1 MPHY and analog RX/TX controls: MPHY RX PWM and termination low-speed controls, PWM clock stable counter, analog TX overrides, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ controls, status registers, RX termination and signal-detect overrides, TX DCC DAC overrides, TX override 2, and analog TX measurement/power/ATB/DCC controls through `ANA_TX_DCC_CTRL1`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated register-map order:

1. Finish an already-open lane 0 RX statistic match register.
2. Finish lane 0 RX statistic controls and lane 0 TX analog override/status/control groups.
3. Define lane 1 ASIC-side override, readback, power, timing, calibration, test, CDR/DPLL, adaptation, statistic, MPHY, analog RX, and analog TX groups.
4. Stop after `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, before subsequent lane 1 analog TX registers.

Runtime sequencing is handled by display/DCN resource and hardware-access code that includes this header and writes MMIO registers through register helper macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, mutate driver objects, or perform validation.

The constants indirectly define how consumers access DPCS hardware state. Fields in this range can affect TX/RX power states, analog clock/data/refgen/reset/serial enables, loopback paths, data rates and lane widths, RX/TX override request/ack paths, RX CDR/VCO/DPLL behavior, adaptation state machines, equalization/termination/DCC calibration, signal detection, MPHY low-speed controls, LBERT test state, counters/status readbacks, and CR-bank/DCC DAC indirect accesses.

Because the file supplies masks and shifts only, correctness depends on pairing these constants with matching offsets and base addresses. A correct field mask used with the wrong `ixDPCSSYS_...` offset can still program unrelated hardware bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs/dpcs_4_2_2_offset.h` and this `dpcs/dpcs_4_2_2_sh_mask.h`, alongside DCN 3.1.5 offset/mask headers.
- `dcn315_resource.c` also defines `DPCS_BASE__INST0_SEG*` constants used with offset macros to produce absolute register addresses for this DPCS block.
- The matching offset file `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` contains offsets for registers visible here, for example `ixDPCSSYS_CR0_LANE0_DIG_ANA_TX_OVRD_OUT`, `ixDPCSSYS_CR0_LANE1_DIG_RX_STAT_MATCH_CTL1`, and `ixDPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`.
- The broader AMD display stack consumes these definitions through generated register-access macros and token-pasting conventions; this chunk itself does not identify each final call site because the field names are usually assembled by macro lists rather than referenced as plain text.
- Neighboring ASIC versions such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dcn_4_1_0_sh_mask.h` contain analogous DPCS field names and layouts, useful for generation consistency checks but not authoritative for this version.

## Risks And Invariants

- The core invariant is exact pairing between every `__SHIFT` and `_MASK` macro for the same register field. Token-pasted consumers are sensitive to spelling, suffix casing, and numeric bit positions.
- The chunk starts inside `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0`; the visible masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY` depend on shift definitions immediately before the requested range.
- Register names are heavily instance-qualified. Lane 0 and lane 1 blocks share many layouts, so copy/generation mistakes can compile while programming the wrong lane or using the wrong field width.
- Several fields are readback/status/ack bits (`*_ACK`, `*_DONE`, `*_STATUS`, `*_RESULT`, `*_VALID`, counter done bits). Treating these as ordinary persistent writable controls would be a consumer-side hardware bug.
- Many fields are override enables paired with override values. Consumers need to set both pieces coherently; writing only the value or only the `*_OVRD_EN` bit can leave hardware-controlled state unchanged or force stale values.
- Power-state and analog control fields influence clocking, reset, refgen, CDR/VCO, DPLL, termination, signal detect, and DCC calibration. Incorrect masks in these areas can cause link-training failure, display instability, hangs, or hard-to-debug analog behavior.
- Indirect CR-bank/DCC DAC controls include address/data/select/request/ack/update fields. Wrong sequencing or mask use can target the wrong internal calibration register.
- Reserved and `NC*` fields are explicitly exposed as masks. Consumers should avoid relying on them unless required by hardware documentation.
- Mixed field-name casing appears in this chunk: generated digital blocks generally use uppercase field names, while some analog TX registers use lowercase names such as `ovrd_dcc_dac_ctrl_sel`. Token-pasting code must preserve exact spelling.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_MATCH_CTL0` is before this range, including the shifts paired with the first four masks in this chunk.
- Lane 0 definitions before this range include earlier digital ASIC override, TX/RX power, CDR/DPLL, and adaptation groups that contextualize the visible lane 0 tail.
- Lane 1 analog TX registers after `DPCSSYS_CR0_LANE1_ANA_TX_DCC_CTRL1`, starting with `DPCSSYS_CR0_LANE1_ANA_TX_TERM_CODE`, continue outside this chunk.
- Later lanes and/or file trailer content, including the final include-guard close, are outside this range.
- The authoritative register offsets, base-address expansion, and MMIO accessor behavior are outside this chunk in the offset header and display resource/register helper code.
- Hardware-required ordering for power transitions, calibration, adaptation reset/status polling, LBERT operation, CDR/DPLL setup, signal-detect tuning, and indirect DCC/CR-bank access is not encoded in this macro-only slice.
