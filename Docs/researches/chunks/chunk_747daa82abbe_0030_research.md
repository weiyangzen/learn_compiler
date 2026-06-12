# Chunk Research: chunk_747daa82abbe_0030

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 71204-73879

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains compile-time C preprocessor constants only: no functions, structs, runtime branches, or executable control flow. The public surface is a set of `#define` macros named as:

`DWC_E12MP_PHY_X4_NS_X4_1_<register>__<field>__SHIFT`
`DWC_E12MP_PHY_X4_NS_X4_1_<register>__<field>_MASK`

The chunk has 1,903 macro definitions: 951 `__SHIFT` constants and 952 `_MASK` constants. The one-count mismatch is because line 71204 starts with the final mask of a register whose earlier shift/mask lines are in the previous chunk.

## API Surface

The macros expose bit-field positions and masks for Synopsys DWC E12MP PHY X4 namespace `DWC_E12MP_PHY_X4_NS_X4_1`. Callers use these constants with MMIO register values to pack, extract, or update individual fields, typically by masking with `*_MASK` and shifting by `*__SHIFT`.

The first part of the chunk covers lane 3 analog and digital analog PHY fields:

- `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`: only the trailing `RESERVED_15_1_MASK` appears in this chunk; the rest is in the previous chunk.
- `LANE3_DIG_ANA_RX_DAC_CTRL_SEL`, `RX_AFE_ATT_VGA`, `RX_AFE_CTLE`, `RX_SCOPE`, `RX_SLICER_CTRL`, `RX_ANA_IQ_PHASE_ADJUST`, `RX_ANA_IQ_SENSE_EN`, `RX_ANA_CAL_DAC_CTRL_EN`, `RX_ANA_SIGNALS_CHANGES_ENABLE`, and `RX_ANA_PHASE_ADJUST_CLK`: RX analog calibration, AFE, CTLE, scope, slicer, IQ phase, update-enable, and self-clear-disable fields.
- `LANE3_DIG_ANA_STATUS_0` and `LANE3_DIG_ANA_STATUS_1`: status/readback fields for clock-shift acknowledge, RX detect results, loopback state, loss-of-signal, calibration result, scope data, and VCO counter.
- `LANE3_ANA_TX_*`: TX override, power, alternate bus, analog test bus, voltage boost, termination code, iboost, clock override, and miscellaneous fields.
- `LANE3_ANA_RX_*`: RX analog test bus, DCC override, power controls, CDR/AFE observation, loopback/deserializer/DFE overrides, calibration muxes, termination, slicer control, and regulator/ATB observation fields.

The second, much larger part is raw common digital memory:

- `RAWCMN_DIG_MEM_CMN2_B0_R0` through `RAWCMN_DIG_MEM_CMN2_B7_R31`: 256 register blocks.
- `RAWCMN_DIG_MEM_CMN3_B0_R0` through `RAWCMN_DIG_MEM_CMN3_B7_R31`: 256 register blocks.
- `RAWCMN_DIG_MEM_CMN4_B0_R0` through `RAWCMN_DIG_MEM_CMN4_B6_R31`: 224 register blocks in this chunk.

Each raw memory register in this range exposes a single `DATA` field with `DATA__SHIFT` equal to `0x0` and `DATA_MASK` equal to `0xFFFFL`, so each represents a full 16-bit word.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping:

1. A partial carry-over line for `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.
2. Complete lane 3 digital analog RX and status register field definitions.
3. Complete lane 3 analog TX/RX override, power, ATB, calibration, and status-related field definitions.
4. Uniform raw common digital memory word definitions for CMN2, CMN3, and part of CMN4.

Consumer code supplies all control flow by deciding when to read/write the corresponding MMIO registers and how to compose these masks and shifts.

## State Model

This file does not own runtime state. It describes hardware register layout for state held in the NBIO PHY hardware. Visible state categories include:

- RX calibration/control state: DAC selection and enable bits, AFE attenuation/VGA/CTLE settings, slicer controls, IQ phase adjustment, and analog signal update strobes.
- RX/TX override state: explicit override bits paired with register-value bits for loopback, clocks, power enables, DCC/AFE enable, DFE/deserializer enable, termination, boost, and slicer settings.
- Observation/status state: RX loss-of-signal, calibration result, scope data, RX detect result, VCO counter, analog test bus selections, and measurement mux selectors.
- Raw memory state: 16-bit data words in common digital memory banks CMN2, CMN3, and CMN4.

Many fields named `RESERVED_*`, `NC*`, or similar are included as masks/shifts. These should be treated as hardware-defined reserved or not-connected bits unless another source establishes valid write semantics.

## Dependencies

The chunk depends on the broader generated register header convention used by AMDGPU ASIC register headers:

- Register address macros are expected elsewhere, likely in the paired `nbio_6_1_offset.h` or adjacent sections of this same generated family. This chunk supplies only field masks and shifts.
- Consumers must include this header through the AMDGPU/NBIO register access layer and combine these constants with the matching register offsets.
- Correct use depends on the underlying hardware register specification for DWC E12MP PHY X4 NBIO 6.1. The macros do not encode access permissions, reset values, side effects, or timing requirements.

The raw common memory definitions are formulaic but still depend on exact generated naming. Code that derives names or expects contiguous bank/register numbering must account for this chunk boundary ending at `CMN4_B6_R31`.

## Risks

- Because this is generated hardware-layout data, a single wrong shift or mask silently corrupts MMIO field programming. The chunk contains no type checking or runtime validation.
- Reserved masks are exposed like ordinary fields. Callers writing whole registers must avoid unintentionally setting reserved or not-connected bits unless the hardware programming guide explicitly permits it.
- Several fields are override-enable/value pairs. Programming the value bit without the corresponding override bit, or leaving an override enabled after a transient operation, can change PHY behavior in ways not obvious from the macro names alone.
- Self-clearing controls appear in the digital analog RX calibration/update/phase-adjust area. Callers need hardware-specific sequencing; the macros only name `*_SELF_CLEAR_DISABLE` bits.
- Raw memory registers expose full 16-bit `DATA` fields, but the semantic content of each word is not visible here. Treating these as generic storage without the relevant microcode/table layout is risky.
- The line range is split at both ends. Automated analysis that assumes each chunk begins and ends on register-block boundaries will miss context for the first partial register and the next CMN4 bank.

## Unresolved Cross-Chunk References

- Previous chunk context is required for the full `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD` register. This chunk contains only `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD__RESERVED_15_1_MASK` at line 71204; its comment and other field definitions are immediately before this range.
- Earlier lane 3 digital analog RX registers such as `LANE3_DIG_ANA_RX_CAL` and `LANE3_DIG_ANA_RX_DAC_CTRL` are visible immediately before this chunk and likely belong to the same programming sequence as the calibration/DAC/select fields here.
- Next chunk context is required for the continuation of `RAWCMN_DIG_MEM_CMN4`: this chunk ends at `CMN4_B6_R31`, while `CMN4_B7_R0` begins at line 73880.
- Register offsets, reset values, access widths, and read/write side effects are not present in this `*_sh_mask.h` chunk and must be resolved from sibling generated headers or hardware documentation.
