# Chunk Research: chunk_2d052179ed8f_0064

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 153957-156457

## Scope

This chunk is a generated-style slice of the DCN 3.2.0 register shift/mask header. It defines preprocessor constants for hardware register fields; it contains no functions, structs, enums, storage objects, executable C statements, or preprocessor conditionals in the requested range.

The visible API surface is 2,067 `#define` entries: 1,033 `__SHIFT` constants and 1,034 `_MASK` constants spanning 426 visible register names. The extra mask entry is from a register that begins before this chunk. Most masks are 16-bit `L` constants for C20 PHY CR-style registers; the PIPE LPC PHY blocks use smaller byte-width masks where the underlying message-bus register fields are narrower.

## APIs And Data Defined

The exported API is the generated macro naming convention:

- `C20_PHY_*__<FIELD>__SHIFT`: bit offset of a named register field.
- `C20_PHY_*__<FIELD>_MASK`: bit mask for that field after shifting.
- Comment lines `//C20_PHY_*` identify the logical register whose fields follow.
- Comment lines `// addressBlock: ...` mark transitions between register address blocks.

Major register groups in this chunk:

- Tail of `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR`: only `VAL_MASK` and `RESERVED_15_6_MASK` are inside this range; the matching shifts and register comment are immediately before it.
- `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_*`: RX lane IRQ enable fields, rate IRQ acknowledge, IQ linear/step code read/write fields, phase-adjust linear update enable, and PMA RX request/reset/ack override and status fields.
- `C20_PHY_CR2_RAWLANEX_DIG_FSM_*`: FSM override controls, jump bank, memory breakpoints, memory address/status monitor, firmware configuration stage, firmware scratch registers 0-11, control-register/memory locks, fast-mode flags, skip-calibration/adaptation controls for TX and RX paths, and RX calibration status.
- `C20_PHY_CR2_RAWLANEAONX_DIG_TX_*`: TX firmware state bits, SRAM recovery controls and counters, CCA wait/start counters, startup/continuous algorithm skip flags, fast TX flags, high-power protection and lane transceiver mode overrides, init/power and disable controls, MPLLA/MPLLB DCC range/full/half code banks 0-3, per-bank/global calibration done flags, DCC code readbacks, calibration bank select, and TX disable input.
- `C20_PHY_CR2_RAWLANEAONX_DIG_RX_*`: RX startup calibration skip bitmaps, startup adaptation skip bitmap, continuous calibration/adaptation skip bitmap, fast RX flags, VGEN/sigdet/ref/DFE/AFE/VGA/CTLE offset fields, DCC and IQ calibration code banks 0-3, calibration-done and bank-select fields, IQ controls and limits, adaptation result banks 0-1 for ATT/VGA/CTLE/DFE taps/IQ/reference error, adaptation done flags, RX-to-TX equalization thresholds, generic adaptation control registers 0-28, CDR detector/recovery controls, RX override input/output fields, PMA override output fields, and RX input/output status fields.
- `addressBlock: c20_phy_lane0_pipe2_rdpcspipemsgbusind`: lane 0 PIPE2 LPC PHY field masks for RX margin controls, elastic buffer, RX/TX/HDP TX controls, common control, C20 vendor-defined register address/data windows, custom SERDES/HDMI rate, width, LFPS, voltage driver overrides, HDP voltage driver overrides, recalibration bank/force/skip/deskeW controls, and recalibration override.
- `addressBlock: c20_phy_lane1_pipe2_rdpcspipemsgbusind`: lane 1 PIPE2 mirrors the same LPC PHY field families as lane 0 with `LANE1` macro prefixes.
- Start of `addressBlock: c20_phy_cr3_rdpcspipecrind`: CR3 support ID code low/high fields and most of `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0`, including ref clock enable/div2/pad/range, bandgap enable, and MPLL short-lock override fields.

## Control Flow

There is no runtime control flow. The only ordering is generated register-map ordering:

1. Complete the tail of a CR2 RAWLANEX RX margin error register.
2. Define CR2 RAWLANEX RX control and FSM field masks.
3. Define CR2 RAWLANEAONX always-on TX and RX calibration/adaptation field masks.
4. Define PIPE2 lane 0 then lane 1 LPC PHY message-bus field masks.
5. Begin CR3 support field masks and stop in the middle of `REFCLK_OVRD_IN_0`.

Runtime sequencing, polling, read/modify/write behavior, and locking are all imposed by consumers that include this header and pair these field masks with register offsets.

## State And Data Effects

This chunk has no direct state effects: it does not allocate memory, modify driver state, access MMIO, or touch hardware by itself.

The constants indirectly describe stateful hardware surfaces. When used by AMDGPU/DCN register helpers, they control or decode:

- RX lane interrupts, rate-change acknowledgements, PMA handshakes, IQ margin/code fields, and phase adjustment update enables.
- PHY firmware FSM execution and debug state, including forced jumps, breakpoints, scratch storage, lock bits, fast paths, and skip bits for startup/rate/continuous calibration.
- TX PLL/DCC calibration code banks and calibration completion state for MPLLA/MPLLB.
- RX DCC/IQ/AFE/DFE/VGA/CTLE/signaldetect/CDR calibration and adaptation code banks, completion flags, and override inputs/outputs.
- Per-lane PIPE2 margining, link control, TX voltage swing/pre/main/post settings, vendor-defined register windows, recalibration, and deskew fields.
- CR3 reference clock override and ID-code fields at the end of the range.

The repeated banked definitions imply hardware state is partitioned by calibration bank, rate mode, lane, and CR block; consumers must select the matching offset/register instance before applying these masks.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, is required to locate the registers whose fields are described here.
- AMDGPU/DCN display code typically consumes these macros through register helper layers that combine offset, base index, shift, and mask constants for read/modify/write operations.
- These definitions depend on the generated ASIC register database for DCN 3.2.0/C20 PHY. The source file alone cannot prove that a field is writable, read-only, sticky, write-one-to-clear, or timing-sensitive.
- The macro namespace is global after inclusion. Consumers rely on the long `C20_PHY_*` prefixes to avoid collisions with other ASIC-family shift/mask headers.
- Hardware behavior depends on other chunks of this file for adjacent CR2/CR3 fields and on source files that encode programming sequences, delays, polling loops, and lane/bank selection.

## Risks And Invariants

- Boundary risk: lines 153957-153958 contain only masks for `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR`; its comment and shifts are before this chunk.
- Boundary risk: line 156457 ends before `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0__RESERVED_15_14_MASK` and before the next `REFCLK_OVRD_IN_1` register, so the final visible CR3 register is incomplete.
- The shift/mask pairs must stay synchronized. A wrong shift with a correct mask, or the reverse, can silently corrupt neighboring reserved or control bits during read/modify/write.
- Many registers are calibration, override, debug, or FSM-control surfaces. Accidental writes can disable calibration, force stale DCC/IQ/DFE codes, alter CDR/signaldetect behavior, or perturb PHY bring-up.
- Repeated bank and lane patterns are easy to mis-index. `BANK_0` through `BANK_3`, lane 0 versus lane 1, full-rate versus half-rate, and data/bypass/phase DCC variants have similar field layouts but different hardware targets.
- Reserved masks are present throughout the chunk. Consumers should preserve reserved bits unless hardware documentation explicitly permits writes; this header does not encode write policy.
- CR2 RAWLANEX, CR2 RAWLANEAONX, lane PIPE2, and CR3 support blocks are adjacent but not interchangeable. Copying masks across block prefixes would target unrelated register layouts.
- The PIPE LPC PHY blocks use 8-bit-looking masks in several registers while CR blocks use 16-bit masks. Generic tooling that assumes uniform 16-bit field width could mishandle these message-bus fields.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `C20_PHY_CR2_RAWLANEX_DIG_RX_CTL_RX_MARGIN_ERROR`, including its `VAL__SHIFT` and `RESERVED_15_6__SHIFT` definitions.
- Earlier chunks contain the beginning of the surrounding `c20_phy_cr2_rdpcspipecrind` and RAWLANEX register blocks, plus include guards and file-level generation context.
- The next chunk continues `C20_PHY_CR3_SUP_DIG_REFCLK_OVRD_IN_0` with the reserved mask, then defines `REFCLK_OVRD_IN_1` and subsequent CR3 support registers.
- Actual register offsets, base indices, and address-block mapping are outside this shift/mask chunk and must be resolved from the matching offset header.
- Register access ordering, wait conditions, interrupt handling, and lane/bank selection are unresolved here because they live in DCN/AMDGPU consumer code rather than this generated macro slice.
