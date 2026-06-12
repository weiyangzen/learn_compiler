# Chunk Research: chunk_955d0a40dac0_0075

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 180691-183187

## Scope

This chunk is a generated-style AMD DCN 3.2 register bitfield header segment. It contains only preprocessor constants: `#define` entries for field shifts and masks, plus comment headers that name the hardware register blocks. There are no C functions, structs, enums, executable statements, or local include directives in this slice.

The range contains 2,073 `#define` entries across 425 visible register field groups. All macros follow the same public API pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually within a 16-bit register value and suffixed with `L`.

## Register Areas Covered

The first large section continues `C20_PHY_CR3_RAWLANEAON2` RX analog/digital lane definitions. The chunk starts inside `C20_PHY_CR3_RAWLANEAON2_DIG_RX_CONT_ALGO_CTL`, defining continuous RX algorithm skip bits for AFE, phase, DFE, DCC, reference-level, VGA, DFE tap, and FOM operations. It then covers `RAWLANEAON2` fast RX flags, VDAC/IDAC offsets, signal-detect calibration, AFE trim, DFE even/odd/high/low/bypass/error offsets, IQ calibration controls, DCC calibration banks 0-3, selected DCC code readouts, adaptation readback banks 0-1, TX equalization threshold assistance registers, adaptation control words 0-28, CDR detector/recovery controls, override input/output registers, PMA override output, RX input controls, and RX output signal-detect status.

The middle section transitions to `C20_PHY_CR3_RAWLANEAON3` and covers TX-side state and calibration support before repeating a similar RX register layout for another always-on raw lane. TX groups include firmware state registers, memory breakpoint and SRAM record controls, CCA loop/wait counters, startup/continuous algorithm controls, fast flags, high-protection and lane transceiver-mode overrides, TX override input, MPLLA/MPLLB DCC calibration banks 0-3, MPLLA/MPLLB calibration-done banks, combined TX calibration done/status registers, DCC code readouts, calibration bank select, and TX input.

The second `RAWLANEAON3` RX section mirrors the `RAWLANEAON2` RX areas: startup calibration algorithm controls, startup adaptation algorithm controls, continuous algorithm controls, fast flags, VDAC/IDAC offset fields, signal-detect/AFE/DFE/IQ/DCC calibration fields, adaptation readback banks 0-1, TX equalization threshold and polarity controls, adaptation control words 0-28, CDR control, RX override inputs/outputs, PMA override output, RX inputs, and RX outputs.

The final visible section begins generic `C20_PHY_CR3_LANEX_DIG_ASIC` lane/TX override definitions. It covers lane loopback and transceiver mode override input, then TX override inputs 0-4 in full and starts TX override input 5. These fields expose TX clock/reset/invert/data/request/low-power/pstate overrides, rate/width/MPLLB/detect-RX/flyover overrides, TX disable/beacon/boost enable controls, cursor/equalization override fields, DCC bypass/equalization calculation bypass, and the first four shift definitions of `TX_OVRD_IN_5`.

## Control Flow

There is no runtime control flow in this chunk. The only effective flow is compile-time name substitution by the C preprocessor. Driver code elsewhere can combine these macros with register access helpers to read, write, mask, and shift hardware register fields.

The repeated pattern implies external control flow in consumers:

1. Read or prepare a raw register word.
2. Use `*_MASK` to isolate or clear a field.
3. Use `*__SHIFT` to align field values.
4. Write the modified word back through AMDGPU/DCN register access infrastructure.

This chunk itself does not enforce sequencing for calibration, adaptation, or override programming. Names such as `STARTUP_ALGO_CTL`, `CONT_ALGO_CTL`, `CAL_DONE`, `FAST_FLAGS`, and `OVRD_*` indicate sequencing-sensitive hardware state, but the sequence logic is outside this file.

## State And Hardware Surface

The macros describe stateful PHY lane hardware fields. Important state categories visible in this chunk include:

- RX startup and continuous calibration/adaptation skip controls for AFE, DFE, DCC, IQ, VGA, reference level, FOM, and margining.
- RX fast-path flags for startup calibration, adaptation, continuous calibration/adaptation, power-up, VCO calibration, and VCO wait.
- Analog calibration offsets for VGEN, reference VDACs, DFE VDACs, CTLE/VGA/AFE IDACs, phase/data/bypass/error paths, and signal-detect thresholds.
- DCC and IQ calibration bank state across banks 0-3, including control ranges, full/half data/bypass/phase values, bank select, code readouts, and calibration done bits.
- Adaptation readback state for attenuation, VGA, CTLE, DFE taps 1-5, DFE tap-1 offsets, IQ values, reference error, and adaptation completion.
- TX support state for firmware states, SRAM recording, calibration done aggregation, DCC code readbacks, CCA counters, high-protection override, lane transceiver mode override, and TX equalization/cursor override fields.
- Lane-level ASIC override state for loopback, transceiver mode, TX reset/clock/data/request/low-power/pstate, rate/width/MPLL selection, boost, FIFO, deskew, driver, and DCC update controls.

Most fields occupy 16-bit layouts, with explicit `RESERVED_*` masks documenting unused or reserved high bits. Multi-bit fields include examples such as DCC control range, calibration code values, TX cursor values, rate, width, pstate, adaptation thresholds, signal-detect calibration values, and IQ/adaptation limits.

## Dependencies

This chunk depends on the broader generated register header contract used by AMDGPU DCN code:

- Consumers need the matching register address definitions, likely from adjacent DCN 3.2 ASIC register offset/header files, because this file only supplies shifts and masks.
- Consumers need register read/write helpers that know the target IP block instance and lane/register address. This chunk does not name helper APIs or address constants directly.
- Macro names encode hardware naming conventions (`C20_PHY`, `CR3`, `RAWLANEAON2`, `RAWLANEAON3`, `LANEX`, `DIG_RX`, `DIG_TX`, `PMA`, `MPLLA`, `MPLLB`), so correctness depends on generated names staying synchronized with the ASIC register database.
- The chunk uses standard C preprocessor semantics only; there are no local type dependencies.

## Risks

The main implementation risk is silent hardware misprogramming if any shift or mask is incorrect. Because these are compile-time constants, the compiler cannot validate that a mask matches the actual register field width or that a consumer uses the correct lane/block macro.

Boundary and duplication risks are also high:

- `RAWLANEAON2` and `RAWLANEAON3` RX sections are structurally similar but not interchangeable. Copy/paste mistakes in consumers could program the wrong lane.
- Many fields have paired value/enable semantics, especially `OVRD_VAL` and `OVRD_EN` fields. Setting a value bit without the corresponding enable bit, or vice versa, may have no effect or force unintended hardware behavior.
- Reserved masks are present throughout. Consumers should avoid writing arbitrary values into reserved bits unless the hardware programming guide explicitly requires it.
- Calibration and adaptation fields appear sequencing-sensitive. The header does not describe ordering, polling, timeout, reset, or calibration-done requirements.
- Some groups expose direct override controls for reset, clock readiness, TX disable, power state, DCC update, and lane loopback; misuse can disrupt link training or display output.

## Unresolved Cross-Chunk References

- The chunk begins after the comment and early context for `C20_PHY_CR3_RAWLANEAON2_DIG_RX_CONT_ALGO_CTL`; lines immediately before 180691 contain the previous register block end and the register header comment for this partially visible block.
- `C20_PHY_CR3_RAWLANEAON2` definitions before this range likely include TX fields and the earlier RX startup calibration/adaptation blocks that establish the full lane-2 layout.
- The `C20_PHY_CR3_LANEX_DIG_ASIC_TX_OVRD_IN_5` block is incomplete in this chunk. Only the shift definitions through `TX_LANE2LANE_DSKW_EN__SHIFT` are in range; the remaining shift definitions, masks, and the following `TX_OVRD_OUT` block continue after line 183187.
- Address definitions for all named registers are outside this chunk, so the report cannot map these shift/mask macros to numeric register offsets.
- Runtime users and programming sequences are outside this chunk; resolving which display/link paths consume these macros requires searching DCN 3.2 driver source and generated register tables beyond this requested range.
