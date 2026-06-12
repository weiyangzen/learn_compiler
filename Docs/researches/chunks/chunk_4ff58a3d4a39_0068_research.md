# Chunk Research: chunk_4ff58a3d4a39_0068

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 163659-166048

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask register-field header. It contains preprocessor constants for C20 PHY CR3 lane register fields, mostly `C20_PHY_CR3_LANE1_*` receive/adaptation fields followed by `C20_PHY_CR3_LANE2_*` transmit and receive/override fields.

The range is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, storage objects, or executable statements. The visible API surface is made of `#define` constants whose names encode a register and a bitfield, and whose values encode either the field's least-significant bit position or its bit mask.

The requested range contains 2,390 visible macro definitions: 1,084 `__SHIFT` definitions and 1,086 `_MASK` definitions grouped by 220 register-comment headers. The mask count is larger because the chunk starts inside `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3` after the corresponding shifts and ends inside `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_EQ_IN_4` before the last mask for that register.

## APIs And Data Defined

- The public macro pattern is `C20_PHY_CR3_<LANE>_<BLOCK>_<REGISTER>__<FIELD>__SHIFT` for field positions and `C20_PHY_CR3_<LANE>_<BLOCK>_<REGISTER>__<FIELD>_MASK` for field masks.
- All values are integer constants, typically 16-bit field masks with an `L` suffix such as `0x00F0L`, `0x8000L`, or `0xFFFFL`; shift values are small hex constants such as `0x0`, `0x7`, `0xc`, and `0xf`.
- The opening visible lines finish the mask side of `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3`, exposing masks for `EYEHO_EN`, `TGG_EN`, and `ESL_TWICE_DSL`.
- Lane 1 receive adaptation control macros cover threshold and adaptation configuration registers `ADPT_CFG_4` through `ADPT_CFG_12`, reset controls, status fields for ATT/VGA/CTLE/DFE taps, slicer controls, DFE VDAC offsets, error slicer levels, DCC IDAC offsets, fast flags, and SSM state/config/final-code registers.
- Lane 1 receive statistics and IQ correction macros cover load values, data masks, match controls, statistic controls, sample counters, statistic counters, calibration-comparator clock controls, stop controls, extended load values, IQC reset/config/status, and related control bits.
- Lane 1 analog receive transfer (`DIG_ANA_XF_RX_*`) macros cover RX control and power override outputs, signal-detect calibration, VCO override outputs, RX calibration, VDAC range selection, DAC control, AFE override inputs, scope/slicer/IQ controls, IQC bypass/data adjustment clocks, loopback, update enable, sampling selectors, termination-code overrides, RX status in/out, and analog CREG fields.
- Lane 2 ASIC transmit macros cover lane override inputs, TX override inputs/outputs, ASIC input/output status, TX override misc, and TX power-control state registers for P0, P0S, P1, and P2.
- Lane 2 TX support blocks cover TX power-up timing, TX control/status, TX DCC control and status, TX statistic registers, clock-alignment controls/status, LBERT pattern/control registers, level-calculation status, FIFO control, and analog TX transfer override/status/CREG fields.
- The final visible block begins Lane 2 ASIC RX override macros: RX override input registers, signal-detect override, VCO override, and EQ override input registers `EQ_IN_0` through the visible part of `EQ_IN_4`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual and generated: register-comment headings are followed by pairs of shift and mask constants for the fields in that register.

The typical consuming flow is indirect:

1. DCN 3.2.0 display, DMUB, IRQ, GPIO, clock, or memory-management code includes `dcn_3_2_0_offset.h` and this matching `dcn_3_2_0_sh_mask.h`.
2. Register-table macros or MMIO helper macros paste symbolic register and field names into the generated `C20_PHY_CR3_*__SHIFT` and `_MASK` macro names.
3. Consumers combine the matching offset macro from `dcn_3_2_0_offset.h` with these field constants to read, write, or update a hardware register bitfield.
4. The hardware register effects occur in the caller's MMIO access path; this header only supplies compile-time constants.

Because of that structure, this chunk influences control flow only by making later MMIO field access compile and target the intended bits. A wrong mask or shift can make caller code test the wrong status bit, set the wrong override-enable bit, or write an adjacent analog/PHY field.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware I/O.
- Its constants describe hardware state layout for Display Core Next 3.2.0 PHY CR3 C20 lane registers.
- State modeled by the Lane 1 receive-adaptation macros includes CTLE/VGA/attenuation/DFE thresholds and update parameters, adaptation resets, adaptation completion/status, slicer and VDAC offsets, RX DCC offsets, SSM control, RX statistics counters, IQ correction state, analog receive calibration and override state, loopback controls, termination codes, and analog CREG settings.
- State modeled by the Lane 2 transmit macros includes ASIC override values and enable bits, TX equalization/pre-driver/FFE/driver fields, power-state timing and status, DCC calibration, statistic counters, clock alignment, LBERT test patterns, FIFO status, analog TX status/override outputs, termination codes, and TX analog CREG settings.
- State modeled by the Lane 2 RX override macros at the end includes reset/invert/data/REQ/LPD/pstate controls, reference and VCO load values, CDR tracking/SSC/disable/loopback controls, RX DCC controls, signal-detect thresholds, VCO config, and EQ override values for ATT/VGA/CTLE/AFE/DFE taps.
- Reserved fields are explicitly represented with `RESERVED_*` masks and shifts. Consumers should normally preserve those bits during read-modify-write operations unless the ASIC programming guide says otherwise.

## Dependencies

- The nearest required companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which provides the register offsets that pair with these field masks and shifts.
- Known local includers of `dcn_3_2_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`.
- Consumers depend on AMD display register helper macros that use generated offset, shift, and mask names for MMIO read/write/update operations. The exact helper expansion is outside this chunk, but the naming convention is part of the compile-time API.
- Closely related generated DPCS headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, show matching C20/DPCS lane register families and provide context that these fields describe link PHY lane control rather than display pipe registers.
- The authoritative source for the numeric field layout is external to this chunk, likely AMD's generated ASIC register database. This file should be treated as generated hardware contract data.

## Risks And Invariants

- The core invariant is exact field-layout fidelity. A one-bit mask or shift error can silently change PHY programming, power sequencing, adaptation, calibration, status polling, or override behavior.
- Shift and mask pairs must stay consistent. A field with shift `0x8` and mask `0x7F00L`, for example, assumes a 7-bit field starting at bit 8; mismatching the pair can corrupt adjacent fields.
- Many fields are override values paired with `*_OVRD_EN` enable bits. Accidentally setting the enable mask instead of the value mask, or vice versa, can force hardware into a manual override path.
- Reserved-bit masks appear frequently and can span most of a register. Callers should not infer that a visible reserved mask is safe to write; it is usually a cue to preserve those bits.
- Repeated lane and block structure is intentional. Lane 1 RX and Lane 2 TX/RX names are similar but not interchangeable; token-pasting consumers rely on the exact lane number and register prefix.
- The chunk starts and ends inside logical register definitions, so chunk-local validation will show incomplete shift/mask pairing unless adjacent chunks are included.
- Because this is a generated header, hand edits create high risk: even formatting-preserving changes to names, suffixes, or numeric constants can break compilation or alter hardware access.

## Unresolved Cross-Chunk References

- Lines before 163659 contain the register heading and shift definitions for `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_3`, plus its earlier masks. This chunk only sees the final three masks for that register.
- Line 166049 contains the missing `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_EQ_IN_4__EQ_DFE_TAP5_OVRD_EN_MASK`; the requested range ends one line before the register is complete.
- The next chunk continues with `C20_PHY_CR3_LANE2_DIG_ASIC_RX_OVRD_OUT_0` and later Lane 2 RX status/output registers, so the full Lane 2 RX override/status surface is not visible here.
- Earlier chunks contain the file prologue, include guard, and the prior DCN 3.2.0 register-field families; later chunks contain the rest of this generated header and the closing guard.
- Exact runtime call sites that program these particular `C20_PHY_CR3_*` fields are outside this chunk. This report can identify includers and likely MMIO-helper use, but not the specific programming sequence for each field.
