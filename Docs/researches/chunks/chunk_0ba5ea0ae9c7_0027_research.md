# Chunk Research: chunk_0ba5ea0ae9c7_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 62030-64418

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The visible API is a run of `#define` constants that describe bit positions and bit masks for DPCS PHY/control/status registers.

The range starts mid-register with the final mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`, then covers the rest of many `DPCSSYS_CR2` lane/control blocks, transitions at line 64142 into `addressBlock: dpcssys_cr3_rdpcstxcrind`, and ends mid-register inside `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`.

## APIs And Data Defined

- The public API surface is a set of field macros named `DPCSSYS_<block>__<field>__SHIFT` and `DPCSSYS_<block>__<field>_MASK`.
- The chunk contains 2,121 visible `#define` directives: 1,063 shift constants and 1,058 mask constants. The difference is caused by chunk boundaries, primarily the start line including a mask whose matching shift is in the prior chunk and the end line stopping before the remaining masks for `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT`.
- Most fields are 16-bit register fields, with masks such as `0x0000FFFFL`, `0x00008000L`, or packed subfields within `0x0000ffff`. The DPCS 4.2.0 variant uses 32-bit-looking zero-padded mask literals throughout this slice.
- Register comment anchors identify 266 visible register groups. They are not C symbols, but they structure the generated field definitions and are useful for pairing all `SHIFT` and `MASK` macros belonging to a register.
- The matching offset API is outside this file in `dpcs_4_2_0_offset.h`, where these register names appear as `ixDPCSSYS_*` indirect-register offsets. This chunk only gives field positions inside those registers.

Major visible register families include:

- CR2 RX adaptation and statistics: slicer controls, DFE error/data offsets, adaptation reset, DAC select controls, CR bank address/data, statistic load/sample/counter/match controls, statistic stop, and calibration comparator clock control.
- CR2 lane digital analog override/status controls: MPHY RX PWM/termination/stable count, ANA TX/RX override outputs, TX/RX termination-code clock overrides, TX equalization override outputs, RX VCO/AFE/CTLE/scope/slicer/IQ/calibration controls, status registers, signal-detect overrides, and TX DCC DAC overrides.
- CR2 lane analog controls: TX override measurement, TX power/alt-bus/ATB/DCC/term/misc/reserved controls, RX clock/CDR/slicer/power/squelch/calibration/ATB/force/reserved controls.
- CR2 raw memory and raw lane PCS/PMA interfaces: raw ROM/RAM fields, PCS TX/RX override inputs and outputs, PCS input/output status, RX adaptation acknowledgement/FOM/txpre/txmain/txpost direction registers, lane number and reserved fields, ATE overrides, RX equalization overrides, TX/RX termination controls, and PH2 calibration.
- CR2 raw lane FSM, IRQ, and control/status blocks: FSM override and monitor fields, fast calibration/adaptation state fields, flag/status/OCLA fields, IRQ status/clear/mask fields for RX/TX/reset/rate/pstate/adaptation/PH2/DCC/loopback events, PMA transfer fields, TX/RX control FSM fields, DCC/off-cancel/adaptation status, and UPCS OCLA.
- CR3 supervisor digital block: ID code fields, reference-clock override, MPLLA/MPLLB divided and HDMI clock override fields, MPLLA/MPLLB enable/divider/VCO/calibration/fractional/SSC/stepsize/charge-pump override fields, supervisor override input, prescaler override input, and the beginning of supervisor override output state fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code through preprocessor expansion when building register read/write/update operations.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register table or helper macros paste a register name into the `ixDPCSSYS_*` offset and `DPCSSYS_*__FIELD_MASK` or `DPCSSYS_*__FIELD__SHIFT` symbols.
3. The driver reads or writes the indirect DPCS register identified by the offset header and uses this chunk's masks/shifts to extract or update fields.
4. The resulting MMIO or indirect-register transaction programs or observes PHY lane state, analog settings, FSM/IRQ state, PLL/supervisor state, or debug/status counters.

This chunk therefore influences control flow indirectly. A wrong bit definition can make otherwise valid driver code branch on the wrong status bit, fail to clear an interrupt, enable the wrong override, or program a PHY/PLL setting into the wrong field.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants describe hardware register layout for DPCS CR2 and CR3 state. Consumers use the constants to manipulate physical link/PHY hardware state.
- Hardware state represented here includes RX adaptation, DFE and slicer parameters, statistic/counter capture, analog TX/RX override paths, TX/RX termination and equalization, signal detect, raw PCS/PMA bridge state, finite-state-machine calibration/adaptation progress, interrupt status/clear/mask bits, MPHY state, and MPLLA/MPLLB supervisor/PLL controls.
- Several registers contain explicit override-enable pairs, for example clock, PLL, term-code, calibration, VCO, signal-detect, and supervisor-state fields. Those pairs imply a two-part state contract: a value field usually has effect only when the corresponding override/enable bit is asserted.
- Many status and IRQ groups have matching status, clear, and mask registers visible in the same slice. Consumers must treat status bits, write-to-clear bits, and mask bits as related but directionally different hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` directly includes this header together with `dpcs/dpcs_4_2_0_offset.h`, `dcn/dcn_3_1_2_offset.h`, and `dcn/dcn_3_1_2_sh_mask.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`; for example this chunk's `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` fields correspond to `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` in the offset header.
- Register access depends on AMD display register helpers included after the generated headers, especially `reg_helper.h` and the resource/register-table setup code in the DCN 3.1 resource implementation.
- Neighbor generated DPCS headers such as `dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related field layouts. They are useful comparison points, but this file is the DPCS 4.2.0 contract used by the visible include site.
- Absolute access semantics are external to this chunk: this header supplies bit layout only, while the offset header supplies register addresses and the runtime accessors decide whether a field is read, written, read-modify-written, or write-one-to-clear.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing a `SHIFT` or `MASK` value can silently move a field update to the wrong bit while preserving compilation.
- `SHIFT` and `MASK` macros are expected to be paired by exact generated names. Chunk-local pair checks need to account for the start and end of this requested range cutting through registers.
- Register and field names are part of the API. Token-pasting consumers can depend on exact prefixes, instance numbers, and suffix shapes such as `__FIELD__SHIFT` and `__FIELD_MASK`.
- Reserved fields are still defined. Consumers should preserve them during writes unless the hardware programming sequence explicitly requires otherwise.
- IRQ blocks distinguish pending/status, clear, and mask registers. Reusing a mask bit from a status register against the corresponding clear or mask register is only safe when the generated field names and bit positions intentionally match.
- Override controls often contain value and enable bits side by side. Programming a value without its enable bit, or leaving an override enabled after a temporary sequence, can alter PHY behavior beyond the intended operation.
- The CR3 supervisor/PLL controls include clock, divider, SSC, fractional, charge-pump, calibration, and state override fields. Incorrect updates here can affect link clock generation rather than a purely local software flag.
- This is a generated hardware contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- The first visible line is `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST__RESERVED_15_8_MASK`; its register comment and matching `DFE_DATA_ODD_VDAC_OFST` field shift/mask definitions are in the prior chunk.
- The chunk ends after `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT__MPLLB_STATE_OVRD_EN__SHIFT`. The remaining `DPCSSYS_CR3_SUP_DIG_SUP_OVRD_OUT` shifts and all corresponding masks for this register continue after line 64418.
- The rest of `dpcs_4_2_0_sh_mask.h` after this range contains additional CR3 supervisor and lane field definitions plus the closing include guard; this chunk is not a standalone complete header.
- Field meanings that require programming order, reset values, read/write permissions, or side effects are not encoded in this header. Those details must come from the hardware register database or the consuming DC/DPCS code.
- Runtime users of individual fields are not all visible from this chunk. The direct include site is known, but token-pasted macro use can obscure which exact fields are exercised by each resource, link encoder, PHY, IRQ, or clock path.
