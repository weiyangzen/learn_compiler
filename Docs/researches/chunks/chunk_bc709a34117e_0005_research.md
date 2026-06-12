# Chunk Research: chunk_bc709a34117e_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 9694-12102

## Scope

This chunk is part of AMDGPU's generated DPCS 4.2.3 shift/mask header. It contains preprocessor constants for register bit positions and bit masks, not executable C. The visible range starts in the middle of the `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` register definition and ends in the middle of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`.

Within the requested line range there are 2,173 visible `#define` entries: 1,161 `__SHIFT` constants and 1,012 `_MASK` constants. They cover 237 visible register groups, mostly `DPCSSYS_CR0_LANE2_*` definitions, followed by the beginning of `DPCSSYS_CR0_LANE3_*`.

## APIs And Data Defined

The chunk exports C preprocessor macros consumed by AMDGPU register access code. There are no functions, structs, enums, or runtime objects in this range.

The macro naming pattern is:

- `DPCSSYS_CR0_LANE{2,3}_<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `DPCSSYS_CR0_LANE{2,3}_<REGISTER>__<FIELD>_MASK` for the corresponding field mask.

Major visible register families include:

- Lane 2 ASIC digital override and interface fields: `DIG_ASIC_RX_OVRD_*`, `DIG_ASIC_TX_OVRD_*`, `DIG_ASIC_LANE_ASIC_IN`, `DIG_ASIC_TX_ASIC_IN_*`, `DIG_ASIC_RX_ASIC_IN_*`, and status/output definitions.
- Lane 2 TX power/control fields: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, TX power-up timing registers, DCC CR bank and DAC control registers, TX clock alignment, and TX LBERT control.
- Lane 2 RX power/control and calibration fields: RX pstate registers, RX power-up timing, VCO calibration control/status, CDR control/status, DPLL frequency bounds, and RX LBERT fields.
- Lane 2 RX adaptation/statistics fields: `DIG_RX_ADPTCTL_ADPT_CFG_0..9`, reset/adaptation status registers, slicer and DFE DAC fields, CR bank address/data, RX statistic load/match/control/count registers, and statistic stop/calibration clock controls.
- Lane 2 analog-facing override and analog register fields: TX/RX override outputs, term-code overrides, TX/RX DAC selection, AFE/CTLE/scope/slicer/phase-adjust controls, analog status, MPHY and signal-detect overrides, TX DCC DAC outputs, and `ANA_TX_*` / `ANA_RX_*` controls.
- Start of lane 3 definitions: lane override input, TX override input/output, RX override output, ASIC lane/TX/RX interface fields, TX pstate and timing controls, DCC controls, TX clock align/LBERT, and initial RX statistic registers.

All constants in this range are literal integer masks or shifts, typically using `0x...L` mask literals and small hexadecimal shift values.

## Control Flow

There is no control flow in this chunk. Runtime behavior appears only when other driver code includes this header and combines these macros with register read/modify/write helpers.

The implicit usage pattern is:

1. A caller selects a DPCS register address from the matching offset header, such as `dpcs_4_2_3_offset.h`.
2. The caller uses the `__SHIFT` and `_MASK` macros from this header to encode a field value before writing, or to extract a field after reading.
3. For override registers, paired value and `*_OVRD_EN` bits decide whether hardware uses software-forced values.
4. For status/statistic registers, the masks identify hardware-reported state such as ACK bits, adaptation status, calibration state, counters, match patterns, and valid/loss flags.

Because this chunk defines only bit metadata, all actual sequencing, polling, side effects, locking, MMIO access, and error handling are outside the requested range.

## State And Data Effects

The chunk does not allocate storage or mutate state. Its constants describe fields that other code can use to affect hardware state.

Important state surfaces represented by the visible fields include:

- Lane power state and data path controls: reset, request/ack, data enable, low-power disable, rate, width, pstate, MPLL selection, detect-RX request, disable, inversion, loopback, and async data bits.
- TX analog/power state controls: reference generator, VCM hold, clocks, word clock, reset, serializer, data enable, RX-detect allowance, voltage boost allowance, DCC compensation calibration, power-up timing, and DCC DAC request/update/ack fields.
- RX analog/power/calibration controls: RX pstate controls, VCO load/status, calibration request/timing/status, CDR tracking/SSC/alignment controls, DPLL frequency and bounds, and adaptation enable/reset/status fields.
- Equalization/adaptation state: AFE gain, CTLE boost, ATT/VGA/DFE tap statuses and overrides, slicer controls, DFE data/error offsets, CTLE/AFE/scope controls, IQ phase controls, and analog signal-change enables.
- Diagnostics/statistics state: LBERT mode/error controls, RX statistic sample/match/control/count fields, statistic counter enables, pause/clock/valid controls, and pattern mask/match fields.

The macros themselves are compile-time state only, but an incorrect value directly changes how runtime code interprets or modifies hardware register bits.

## Dependencies

- This header is protected by `_dpcs_4_2_3_SH_MASK_HEADER` and is part of `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/`.
- It depends structurally on the paired address/offset header for the same IP version, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which defines `ixDPCSSYS_CR0_LANE2_*` and `ixDPCSSYS_CR0_LANE3_*` register addresses corresponding to these masks.
- It follows the AMD ASIC register header convention also visible in sibling generated headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and `dpcs_4_2_2_sh_mask.h`.
- Consumers are expected to be AMDGPU display/link code that includes generated register headers and uses common register macros or helpers to shift, mask, set, and read bitfields.
- Field semantics depend on hardware documentation or the register generator source; this chunk alone exposes names and bit layouts, not protocol timing requirements.

## Risks And Invariants

- The chunk boundaries are not semantic boundaries. Line 9694 starts after the first half of `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0`, and line 12102 stops before the remaining masks for `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1`.
- Shift/mask pairs must remain consistent. For example, a field's `_MASK` must align with its `__SHIFT` and declared bit width; there is no local compile-time validation in this header.
- Register address alignment is external. A correct mask used with the wrong `ix...` register from the paired offset header can silently write unrelated hardware bits.
- Many registers expose override enable bits. Accidentally setting a value bit without its `*_OVRD_EN` companion may have no effect; setting an override enable with a wrong value can force PHY behavior and destabilize link bring-up, training, power transitions, or diagnostics.
- Reserved field masks are present throughout the range. Runtime code should avoid writing non-reset values into reserved fields unless the hardware sequence explicitly requires it.
- The lane 2 and lane 3 blocks are near-duplicate generated layouts. Manual edits can easily introduce lane skew where one lane's field definition differs from its siblings.
- Some mask literal widths in this file use compact 16-bit-looking forms such as `0xFC00L`. Sibling generated files sometimes use wider zero-padded forms. Formatting-only rewrites must not change numeric values or suffixes.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` is before this chunk; the first visible lines are only its later masks.
- The rest of `DPCSSYS_CR0_LANE3_DIG_RX_STAT_STAT_CTL1` continues after line 12102, including masks for fields whose shifts are visible in this chunk.
- Earlier chunks define lane 0, lane 1, and earlier lane 2 register groups; later chunks continue lane 3 and likely subsequent DPCS blocks.
- The paired offset constants and any base-address mapping are outside this chunk.
- The actual driver call sites that include this header, choose registers, perform MMIO access, and enforce ordering/polling are outside this chunk.
- The generator or hardware source database that produced these shift/mask macros is not visible in this range, so semantic validation of each bit position requires cross-checking generated sources or hardware specifications.
