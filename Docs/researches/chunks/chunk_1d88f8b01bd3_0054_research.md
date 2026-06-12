# Chunk Research: chunk_1d88f8b01bd3_0054

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 131297-133927

## Scope

This chunk is a generated-style section of the AMD DPCS 4.2.3 shift/mask header. It defines C preprocessor `__SHIFT` constants for C20 PHY CR1 lane-related registers. The range is data-only: there are no functions, structs, enums, inline helpers, executable statements, masks, or address offsets here.

The visible content contains 583 register comment blocks and 2,048 `#define` lines, all of them shift definitions. The macros use the pattern `<REGISTER>__<FIELD>__SHIFT` and assign hexadecimal bit positions within 16-bit-looking register fields, including many `RESERVED_*` field boundaries.

## APIs And Data Defined

- Public API surface is a large set of preprocessor constants consumed by register access macros and generated register tables.
- The first visible register block is `C20_PHY_CR1_RAWLANEAON2_DIG_RX_ADPT_VGA_BANK_0`; the range starts after the beginning of the wider RAWLANEAON2 RX adaptation-bank sequence.
- The last visible register block is `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`, but only three fields are visible in this chunk: `RX_ANA_MEAS_ATB_RX_9_6`, `RX_ANA_MEAS_ATB_SUM_O`, and `RX_ANA_MEAS_ATB_SUM_E`.
- Major visible prefixes are:
  - `C20_PHY_CR1_RAWLANEAON2_DIG_RX`: 84 register blocks covering RX adaptation status, DFE offsets, TX-equalization feedback thresholds, generic adaptation controls, CDR detection, overrides, and RX in/out status.
  - `C20_PHY_CR1_RAWLANEAON3_DIG_TX`: 61 register blocks covering TX firmware states, SRAM recovery, startup/continuous algorithm controls, high-power protection overrides, lane mode, MPLLA/MPLLB DCC calibration banks, calibration done status, DCC code outputs, and TX inputs.
  - `C20_PHY_CR1_RAWLANEAON3_DIG_RX`: 180 register blocks covering RX calibration/adaptation algorithm controls, VDAC/IDAC offsets, DCC/IQ calibration banks 0-3, adaptation banks 0-1, CDR control, overrides, and RX in/out status.
  - `C20_PHY_CR1_LANEX_DIG_ASIC`: 45 register blocks bridging ASIC-visible lane/TX/RX override inputs and outputs, including EQ, CDR/VCO, signal-detect, and miscellaneous override controls.
  - `C20_PHY_CR1_LANEX_DIG_TX`: 31 register blocks covering TX power-state controls, power-up timing, DCC status, statistics, clock alignment, LBERT, and FIFO control.
  - `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX`: 35 register blocks for TX analog transfer controls, term-code overrides, DCC calibration controls, equalization status/overrides, analog status, and TX analog CREG fields.
  - `C20_PHY_CR1_LANEX_DIG_RX`: 106 register blocks for RX power-state controls, VCO calibration, LBERT, CDR, DPLL frequency bounds, adaptation controller configuration/status, DFE/slicer/DCC offsets, SSM state, statistics, and IQC controls.
  - `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX`: 41 register blocks for RX analog transfer controls, power and VCO overrides, signal-detect calibration, RX calibration DAC controls, AFE overrides, scope/slicer/IQ controls, loopback, term-code overrides, status, and RX analog CREG fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro expansion.

The typical consuming flow is:

1. A driver source includes this generated shift/mask header together with DPCS offset/base headers.
2. Register-table macros paste a register name and field name into `<REGISTER>__<FIELD>__SHIFT`.
3. Read/modify/write helpers use the shift value, usually with a matching mask macro from another part of the same header, to pack or extract a field value.
4. Hardware programming paths then read or write the corresponding PHY register through AMDGPU/DRM register-access helpers.

These definitions therefore influence control flow indirectly. An incorrect shift can make later code enable the wrong override bit, poll the wrong status bit, or encode calibration values into the wrong bit slice.

## State And Data Effects

- The chunk has no mutable state and performs no MMIO access itself.
- Its constants describe bit positions for hardware state controlled elsewhere.
- Visible state domains include RX adaptation results, DFE tap and slicer offsets, IQ calibration, CDR/DPLL/VCO controls, TX/RX power states, lane mode overrides, ASIC override paths, MPLL and DCC calibration banks, LBERT test controls, statistic counters, analog transfer controls, term-code controls, loopback, signal detect, and analog calibration/status registers.
- Many registers expose paired value and override-enable fields, for example `*_OVRD_VAL` with `*_OVRD_EN`, or a control value with a self-clear-disable bit. Consumers must program these in the expected sequence; the chunk only supplies bit positions.
- Banked state is prominent. The range includes adaptation banks 0-1, DCC/IQ calibration banks 0-3, MPLLA/MPLLB DCC banks 0-3, and repeated RX/TX per-lane register shapes.

## Dependencies

- This file depends on the generated DPCS register naming contract for ASIC DPCS 4.2.3. The macro names are the API; token-pasting consumers require exact spelling and suffix order.
- Matching mask macros are outside this specific line range, likely elsewhere in `dpcs_4_2_3_sh_mask.h` using the same `<REGISTER>__<FIELD>_MASK` naming pattern.
- Register offsets and base indices are not in this chunk. Consumers need the corresponding DPCS offset header and SoC base-address definitions to turn these fields into absolute MMIO accesses.
- Runtime users are AMD GPU DRM/display PHY bring-up, link training, calibration, diagnostics, and low-level register access paths that configure C20 PHY CR1 lane TX/RX behavior.
- The semantics of hardware fields such as DCC, CDR, IQC, SSM, VCO, LBERT, DFE, CTLE, VGA, and ATT are defined by the PHY hardware/register specification, not by this preprocessor-only chunk.

## Risks And Invariants

- Bit positions are hardware ABI data. Changing a numeric shift or macro name can silently corrupt PHY programming even when compilation still succeeds.
- `RESERVED_*` shifts are meaningful boundaries for field packing and diagnostics. Treating reserved fields as writable state may violate hardware requirements.
- Similar repeated blocks invite copy/paste mistakes. RAWLANEAON2 and RAWLANEAON3 blocks have closely matching RX adaptation sequences, and banks 0-3 often differ only in the bank suffix.
- Override-enable bits must not be confused with override values. Many fields place value bits at low positions and enable bits at higher positions in the same 16-bit register.
- Status and input/output naming is directional: `*_OVRD_IN`, `*_OVRD_OUT`, `*_ASIC_IN`, `*_ASIC_OUT`, `*_STAT_IN`, and `*_STAT_OUT` should not be treated as interchangeable even when field names look similar.
- The chunk is not a standalone header slice. It lacks include guards, surrounding mask definitions, offset definitions, and any code that explains legal programming order.
- Several calibration-related controls appear to be self-clearing or have self-clear-disable fields. Consumers must preserve those semantics when batching register writes.

## Unresolved Cross-Chunk References

- The line range begins within an ongoing generated register-map sequence. `RAWLANEAON2_DIG_RX_ADPT_VGA_BANK_0` is visible, while the likely preceding adaptation block for bank 0 is outside the chunk.
- The range ends inside `C20_PHY_CR1_LANEX_DIG_ANA_XF_RX_ANA_CREG02`; additional fields for that register may continue after line 133927.
- Matching `_MASK` constants for these `__SHIFT` definitions are not visible in this chunk, so field widths cannot be fully verified from the requested range alone.
- Register offset macros, base-address tables, and the C code that performs MMIO reads/writes are outside the chunk.
- The authoritative generator or hardware database for DPCS 4.2.3 is not visible here, so repeated fields, reserved ranges, and bank coverage must be treated as generated hardware contract rather than inferred source logic.
