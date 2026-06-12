# Chunk Research: chunk_9d7656e5d3f1_0059

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 141917-144310

## Scope and Structure

This chunk is a generated AMD DCN 4.1.0 ASIC register shift/mask header fragment. It contains preprocessor constants only: `#define` symbols for bit shifts and bit masks, grouped by comment markers of the form `//DPCSSYS_CR3_...`. There are no C functions, structs, enums, inline helpers, runtime branches, or local storage definitions in the requested range.

The slice starts in the middle of the `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` group, after several earlier `MPLLA_*__SHIFT` definitions that are outside this chunk, and ends in the middle of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2`, before its reserved shift and all mask definitions. The visible range contains 2,173 `#define` entries.

## APIs and Exports

The exported surface is a large set of C preprocessor symbols used by AMD display driver register access code. The naming scheme is:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset of a register field.
- `<REGISTER>__<FIELD>_MASK` for the field mask already positioned in the register word.

All constants in this chunk use 16-bit-looking masks with an `L` suffix, matching the surrounding generated register headers. Consumers are expected to combine these with register addresses from companion offset/header files and with common AMDGPU/DCN register access helpers or field macros. This chunk itself does not expose callable APIs.

Major exported register groups visible here include:

- `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` through `CTR7` and `CTR_PMIX`: analog MPLL A/B control fields for PLL ring, calibration current, VREG, charge pump, PFD, latch, DAC, reset, level conversion, PMIX mode, DLL, and reserved regions.
- `DPCSSYS_CR3_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR3_SUPX_DIG_MPLLB_*`: digital MPLL power override/status/timer/calibration/spread-spectrum field constants for both MPLL A and MPLL B.
- `DPCSSYS_CR3_SUPX_DIG_CLK_RST_*`, `RTUNE_*`, and `DIG_ANA_*`: supervisor clock/reset timing, reference/bandgap power-up timing, resistor-tuning configuration/status/set values, MPLL analog override outputs, RTUNE analog override, analog status, bandgap override, and PMIX override fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: per-lane ASIC-facing TX/RX override input/output, ASIC input/output, RX EQ/CDR/VCO sideband, OCLA, and lane/master clock/shift control field constants.
- `DPCSSYS_CR3_LANEX_DIG_TX_*`: TX power-state and power-up timing fields, DCC DAC control/address/acknowledge fields, TX clock alignment, and TX LBERT controls.
- `DPCSSYS_CR3_LANEX_DIG_RX_*`: RX power-state and timing fields, VCO calibration controls/status/time fields, RX CDR/DPLL controls/status, RX adaptation controls/status, DAC selector fields, statistic matcher/counter controls, MPHY controls, and RX LBERT error/control fields.
- `DPCSSYS_CR3_LANEX_DIG_ANA_*`: analog TX/RX override fields for TX lane power/equalization/termination/DCC, RX control/power/VCO/calibration/AFE/CTLE/scope/slicer/IQ/termination/MPHY/signal-detect, plus analog status fields.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is declarative and positional:

1. A comment names one hardware register.
2. One or more `__SHIFT` constants define each field's low bit.
3. Corresponding `_MASK` constants define the occupied bits.
4. The next comment starts the next register group.

For consumers, the runtime control flow happens elsewhere when code reads or writes hardware registers and applies these masks/shifts. This header only supplies the numeric constants that those operations depend on.

## State and Data Model

This chunk models hardware register layout state, not software-owned state. The constants define:

- MPLL A/B state fields: enable, reset, lock, calibration, DAC, power, timers, spread type, divider/clock controls, standby, gearshift, and analog current/charge-pump settings.
- Supervisor analog state: bandgap/reference regulator override and status, RTUNE configuration/results, and PMIX controls.
- Per-lane TX state: power states `P0`, `P0S`, `P1`, `P2`, RX-detect allowance, VBOOST allowance, DCC calibration control, timing windows, LBERT test pattern control, lane clock alignment, repeater/master-lane handshakes, and analog override outputs.
- Per-lane RX state: power states, AFE/clock/CDR/deserializer enables, VCO frequency/calibration reset and continuous calibration, CDR/DPLL setup, adaptation controls for ATT/VGA/CTLE/DFE/slicers, statistic match/counter machinery, termination, MPHY/PWM, signal detect, scope/IQ, and calibration DAC controls.

Reserved fields are explicitly present in many groups. Their masks make untouched-bit preservation important for read-modify-write users.

## Dependencies and Integration Points

This header fragment depends on the broader generated DCN ASIC register set:

- Companion address/register headers define the register offsets corresponding to the names used here.
- Common AMDGPU/DCN macros and register helpers interpret `*_SHIFT` and `*_MASK` symbols when packing and extracting fields.
- Other chunks of this same file complete register groups that are split by the requested line boundaries.
- Hardware programming sequences in DRM AMD display code depend on these constants matching the ASIC specification exactly.

The chunk has no include statements or local dependencies of its own in this range, but it is intended to be included by C sources or generated register tables that need DCN 4.1.0 bitfield definitions.

## Risks and Edge Cases

- Boundary split risk: `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` is incomplete at the start of this chunk; its earlier `MPLLA_*__SHIFT` definitions are above line 141917. `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is incomplete at the end; its `RESERVED_15_5__SHIFT` and all `_MASK` entries are below line 144310.
- Generated-header correctness risk: any typo in a mask/shift symbol, field width, or bit position can silently misprogram display PHY/PLL hardware. There is no type checking around preprocessor constants.
- Read-modify-write risk: many registers contain reserved fields. Callers must avoid writing arbitrary values into reserved masks unless the generated programming sequence explicitly owns the whole register.
- Override-enable pairing risk: many fields have adjacent `*_OVRD_EN`, `*_OVRD_IN_EN`, or self-clear-disable bits. Consumers need to set the enable/control bit consistently with the value bit; this chunk only declares the layout and cannot enforce sequencing.
- A/B and lane symmetry risk: MPLLA/MPLLB and TX/RX P-state groups are highly repetitive. Copy/paste or generated-table mismatches outside this header can accidentally pair an MPLLA field with an MPLLB register or use a P-state field from the wrong state.
- Partial-width timing risk: several timers split high bits across separate registers, such as TX VCM hold and VBOOST disable timing. Consumers must combine adjacent groups correctly.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` is in the previous chunk and is needed to see the complete set of shift definitions for that register.
- The remainder of `DPCSSYS_CR3_LANEX_DIG_ANA_TX_OVRD_OUT_2` is in the next chunk and is needed to pair the visible shifts with masks.
- Register address definitions, generated block tables, and the actual driver call sites are outside this chunk, so this report cannot identify every runtime consumer of these macros.
- Any semantic meanings of field encodings, such as numeric timer units, PLL mode values, DFE tap encodings, or RTUNE state values, are not present in this header fragment and must be resolved from hardware specs, generated register databases, or driver programming sequences in other files.
