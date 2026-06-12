# Chunk Research: chunk_557b746a7f81_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 63254-65664

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header section. It contains preprocessor constants only: each register field has a `__SHIFT` macro and, when visible in the range, a matching `MASK` macro. There are no functions, structs, enums, inline helpers, branches, or runtime statements in this chunk.

The range starts inside the `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` register definition, after its field shift macros and at its reserved mask. It then covers the tail of CR3 lane 0 analog TX registers, nearly all CR3 lane 1 digital and analog TX/RX field masks, and the beginning of CR3 lane 2 digital ASIC override definitions. The range ends at `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN`, before the rest of lane 2 ASIC input/output and analog definitions.

## APIs And Register Surface

The API surface is the macro namespace exported by the header. Consumers include this header with the matching offset header, then use the `DPCSSYS_*__FIELD__SHIFT` and `DPCSSYS_*__FIELD_MASK` constants to compose register reads/writes through AMD display register helpers.

Major groups visible in this chunk:

- `DPCSSYS_CR3_LANE0_ANA_TX_*`: lane 0 analog TX power, alternate bus, ATB measurement, DCC DAC/control, termination code, override clock, miscellaneous TX tuning, and reserved registers.
- `DPCSSYS_CR3_LANE1_DIG_ASIC_*`: lane 1 digital/ASIC override and observed ASIC wiring for lane loopback, TX control, RX control, equalization, CDR/VCO load values, ACK/status outputs, and OCLA.
- `DPCSSYS_CR3_LANE1_DIG_TX_PWRCTL_*`: TX pstate definitions for P0/P0S/P1/P2, TX power-up timing registers, and DCC CR-bank/DAC control registers.
- `DPCSSYS_CR3_LANE1_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR3_LANE1_DIG_TX_LBERT_*`: TX clock alignment and LBERT control fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_PWRCTL_*`: RX pstate and RX power-up timing fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_CDR_*` and `DPCSSYS_CR3_LANE1_DIG_RX_DPLL_*`: RX CDR controls/status and DPLL frequency/bound fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_ADPTCTL_*`: RX adaptation configuration, reset, ATT/VGA/CTLE/DFE status, slicer/VDAC offsets, DAC selector, and CR-bank access fields.
- `DPCSSYS_CR3_LANE1_DIG_RX_STAT_*`: RX statistic/match/control/sample/counter fields and calibration clock control.
- `DPCSSYS_CR3_LANE1_DIG_MPHY_*`: MPHY RX PWM, term low-speed, and analog PWM clock-stable count fields.
- `DPCSSYS_CR3_LANE1_DIG_ANA_*`: digital-to-analog override outputs and analog status for TX, RX, VCO, calibration, DAC control, AFE/CTLE, scope, slicer, IQ phase/sense, signal-change enable, term-code clock, MPHY, sigdet, and TX DCC DAC.
- `DPCSSYS_CR3_LANE1_ANA_TX_*` and `DPCSSYS_CR3_LANE1_ANA_RX_*`: lane 1 analog TX/RX local fields for power, ATB measurement, DCC, termination, clocking, slicer, signal detect, calibration, and reserved regions.
- `DPCSSYS_CR3_LANE2_DIG_ASIC_*`: initial lane 2 digital ASIC lane/TX/RX override fields through `RX_OVRD_OUT_0` and the first `LANE_ASIC_IN` fields.

The chunk contains 2,176 `#define` lines over 236 unique register names.

## Control Flow

There is no local control flow. The only sequencing is declarative:

- Comment lines identify a register.
- A run of `__SHIFT` macros names the bit offset of each field.
- A run of `MASK` macros names the bitmask for the same fields.
- Reserved and `NC*` fields are included so generated code can preserve or clear bit ranges consistently with the register specification.

Runtime control flow is created in external AMD display code that includes this header and passes these macros to register access helpers. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs_4_2_3_sh_mask.h`; the offset header supplies `ixDPCSSYS_*` addresses while this chunk supplies field encoding.

## State And Data

The state represented here is hardware register layout state, not C program state. Each field macro encodes one of:

- Boolean control/status bits such as `REQ`, `ACK`, `RESET`, `DISABLE`, `INVERT`, `DATA_EN`, `CLK_RDY`, loopback enable, override-enable, and pstate/rate/width selectors.
- Multi-bit tuning values such as TX pre/main/post cursor, DCC DAC selection/range, CDR phase detector settings, DPLL frequency bounds, VCO load values, adaptation thresholds, DFE tap values, slicer levels, and statistic counters.
- Analog measurement and test bus selectors such as ATB, JTAG, calibration muxes, DAC control, phase adjust, scope, and sigdet fields.
- Reserved or non-connected fields whose masks document bit ownership even when software should not use them semantically.

Most field masks are 16-bit values ending in `L`, matching the visible CR lane register field widths. Nearby older DPCS variants sometimes use wider-looking `0x0000....L` literals for equivalent masks, so preserving the literal style in this file matters for generated-header consistency even when the numeric value is the same.

## Dependencies

Direct dependencies are preprocessor-level:

- The matching address definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which selects this DPCS register layout for DCN 3.1.6 resource code.
- Display register helper macros and structures outside this chunk consume the `_MASK` and `__SHIFT` names by token concatenation or explicit macro references. The visible nearby link-encoder headers define DPCS mask/shift lists for a subset of DPCS fields, but most names in this chunk are low-level generated register metadata rather than directly hand-referenced symbols.
- Hardware semantics come from the DPCS CR3 lane register specification. This file only records shifts and masks; it does not define valid value ranges beyond the mask width or the required programming order for power, calibration, CDR, or adaptation operations.

## Risks

- A wrong mask or shift silently corrupts register programming. Many fields are adjacent control/override-enable pairs, so off-by-one shifts can turn an override value into an enable bit or affect reserved bits.
- Lane numbering is part of the symbol contract. Lane 1 and lane 2 blocks are structurally similar; copy/paste mistakes between `LANE1` and `LANE2` would compile but target the wrong CR lane when paired with the offset header.
- The range includes power sequencing, CDR/VCO calibration, RX adaptation, DFE, and analog override fields. Incorrect use can destabilize link training, calibration, loopback, low-power states, or signal-detect behavior.
- Reserved and `NC*` masks should not be treated as free software-controlled bits. Their presence is for register-layout completeness and read/modify/write hygiene.
- Generated-header consistency matters. The same register families exist in other DPCS/DCN headers; changing only this file can create ASIC-version divergence that is hard to see at compile time.
- Since this chunk starts and ends mid-lane coverage, a merged report must avoid concluding that lane 0, lane 1, or lane 2 definitions are complete based only on this range.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` begins before line 63254; this chunk only sees its reserved mask before continuing to later lane 0 analog TX registers.
- Earlier CR3 lane 0 digital/analog register definitions are outside this chunk, so lane 0 coverage is only partial here.
- The rest of `DPCSSYS_CR3_LANE2_DIG_ASIC_LANE_ASIC_IN` and subsequent lane 2 TX/RX/analog definitions continue after line 65664.
- Include guards, license header, address-block comments, and top-level generated-file context are outside this line range except as checked nearby.
- Register access sites that use these fields through token-pasting helper macros may not contain the literal macro names, so usage cannot be fully resolved from this chunk alone.
