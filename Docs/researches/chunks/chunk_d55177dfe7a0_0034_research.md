# Chunk Research: chunk_d55177dfe7a0_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 78717-81093

## Scope

This chunk is a data-only slice of the generated DPCS 4.2.0 shift/mask header. It defines C preprocessor bitfield constants for `DPCSSYS_CR3` registers, covering the end of the raw always-on lane-X digital region, most of the supervisor/PLL/analog support region, and the beginning of the lane-X ASIC and TX power-control region.

The chunk contains 2,133 `#define` lines grouped under 244 register comment headers. There are no functions, structs, enums, typedefs, includes, conditionals, or executable statements in this range.

The range starts cleanly at `DPCSSYS_CR3_RAWAONLANEX_DIG_RX_IQ_PHASE_ADJUST`. It ends inside `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`: only that register's shift macros are visible here, while its masks continue after line 81093.

## APIs And Data Defined

The public API surface is the generated macro contract used by AMDGPU display/DPCS register access code:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` gives a field's least significant bit position.
- `DPCSSYS_CR3_*__<FIELD>_MASK` gives the already-shifted field mask.
- Register comment lines, for example `//DPCSSYS_CR3_SUPX_DIG_MPLLA_OVRD_IN_0`, delimit related field macros but do not define symbols.
- Most layouts are 16-bit register shapes with masks ending in `L`; reserved fields are explicitly named, such as `RESERVED_15_8`, `RESERVED_15_2`, or `RESERVED_15_15`.

Major register families visible in this chunk:

- `DPCSSYS_CR3_RAWAONLANEX_DIG_*`: lane-X raw always-on digital fields for RX phase and PLL coarse tune, initial power-up status, RX adaptation values, fast calibration flags, signal-detect control/status, DCC calibration codes, firmware/adaptation/calibration configuration, and lane transceiver mode overrides.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital fields for ID code, reference clock and MPLLA/MPLLB clock overrides, MPLLA/MPLLB override inputs, spread-spectrum parameters, charge-pump controls, ASIC inputs, bandgap/RTUNE controls, MPLL power-control status/timers/calibration, SSC spread type, and analog override outputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: supervisor analog fields for prescaler, RTUNE, bandgap, switch power measurement, and MPLLA/MPLLB analog control/ATB/reserved registers.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*`: ASIC-facing lane/TX/RX override inputs and outputs, lane ASIC inputs, TX/RX ASIC input/status registers, RX EQ and CDR VCO inputs, and OCLA enable fields.
- `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_*`: TX power-state controls for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing registers `TX_PWRUP_TIME_0` through the shift half of `TX_PWRUP_TIME_5`.

Representative field patterns include single low-byte `data` fields with upper reserved bits, packed enable/value override pairs, two 8-bit timing or calibration fields in one register, full-width 16-bit values, and multi-bit state fields for lane mode, P-state, rate, width, PLL dividers, fractional-N configuration, RTUNE codes, and calibration counters.

## Control Flow

There is no runtime control flow in this chunk. Ordering follows the generated hardware register-map order.

The indirect consuming flow is:

1. Driver code includes this header with the matching DPCS 4.2.0 offset/header definitions.
2. Register helpers choose a register address from the offset definitions.
3. Field helper macros or token-pasting register accessors use the `__SHIFT` and `_MASK` symbols from this file to encode writes or decode reads.
4. The resulting MMIO operations program or inspect RX/TX calibration, PLL, signal-detect, lane override, ASIC interface, RTUNE, bandgap, and TX power-control hardware.

This chunk can affect runtime behavior only through compile-time constants. If a mask or shift is wrong, the actual read-modify-write logic elsewhere may touch the wrong hardware bits even though no executable code exists here.

## State And Data Effects

The chunk owns no mutable software state and performs no reads or writes. It describes hardware state fields that other code may access.

Hardware state represented by the macros includes:

- RX lane state: IQ phase adjustment, adaptation ATT/VGA/CTLE/DFE tap values, adaptation completion, fast RX calibration/adaptation flags, slicer control, common calibration status, LOS/signal-detect filtering, RX DCC calibration code banks, RX VREF generation, and lane transceiver mode.
- TX and lane state: TX DCC bank address/data/control, TX/RX override values, TX and RX ASIC bridge inputs/outputs, TX power states, TX reset/clock/data/serial enable timing, lane loopback, lane master/shift controls, and OCLA capture enables.
- PLL and supervisor state: MPLLA/MPLLB enable/divider/SSC/fractional-N/charge-pump settings, PLL power-control status and timers, analog DAC outputs, bandgap controls/status, reference clock and HDMI/div clock overrides, prescaler, RTUNE set/stat/calibration values, and analog PMIX override outputs.
- Firmware/configuration state: raw lane firmware memory/adaptation/calibration configuration fields and multiple override-input/override-output mirrors.

Repeated A/B structures are semantically important. MPLLA and MPLLB registers often have matching layouts but distinct prefixes and independent state. Similarly, override value bits are commonly paired with adjacent override-enable bits; consumers must set both correctly for the hardware override path to take effect.

## Dependencies

- The numeric values depend on the external ASIC register specification or generator that produced `dpcs_4_2_0_sh_mask.h`; the generator metadata is not visible in this chunk.
- Consumers need the matching DPCS 4.2.0 register offset definitions to map these field constants to actual MMIO addresses.
- AMDGPU/DC register helper code elsewhere supplies the include path, token-pasting conventions, read/write helpers, and read-modify-write behavior.
- The meaning of field names depends on hardware concepts defined outside this file: DPCS CR3, raw always-on lane-X, SUPX, LANEX, MPLLA/MPLLB, DCC, RTUNE, PMIX, bandgap, SSC, CDR, signal detect, RX EQ, and TX power states.
- Neighbor chunks are needed for field groups immediately before and after this range, and for confirming how repeated lane/supervisor regions relate to CR0/CR1/CR2/CR3 or other instances.

## Risks And Invariants

- Macro names are a compile-time API. Token-pasting call sites can fail to compile if any register or field suffix changes, even if the numeric bit layout is unchanged.
- Shift/mask pairs must remain consistent with each other and with the hardware manual. This generated header has no local validation.
- Reserved masks are still meaningful. Read-modify-write users must not infer that reserved fields are safe to write merely because named masks exist.
- Many registers pack value bits beside enable bits. Off-by-one shifts can silently convert a value update into an override enable, disable, reset, calibration force, or reserved-bit write.
- Repeated MPLLA/MPLLB and input/output mirror layouts are easy to copy incorrectly. The same mask value under a different prefix does not necessarily control the same hardware path.
- The chunk ends mid-register. Any completeness or balance check must account for `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5` masks being outside this requested range.
- Because this is generated low-level hardware data, manual edits risk diverging from the ASIC database and making future generated diffs noisy or misleading.

## Unresolved Cross-Chunk References

- Lines before 78717 contain the preceding raw always-on lane-X DFE VDAC offset registers. This chunk begins with the next complete register, so no opening register block is missing here.
- Lines after 81093 contain the masks for `DPCSSYS_CR3_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`, specifically the masks for `TX_RXDET_TIME`, `FAST_TX_RXDET`, `TX_RESET_TIME`, `TX_SERIAL_EN_TIME`, and `RESERVED_15_15`.
- Later chunks are needed for the rest of the `LANEX_DIG_TX_PWRCTL` group, including DCC CR bank address/data, DAC controls, DAC selection/ack, and any subsequent TX power-control fields.
- Offset macros and call sites are outside this chunk, so this report cannot determine absolute register addresses, access permissions, reset values, legal enum values, or whether any field is read-only, write-only, latched, write-one-to-clear, or protected by sequencing constraints.
- Hardware sequencing for PLL power-up, RX/TX calibration, signal-detect filtering, RTUNE, and TX P-state transitions is not represented in this header and must be recovered from driver code or the register specification.
