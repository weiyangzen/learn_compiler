# Chunk Research: chunk_cb88684eb1c0_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 58402-60825

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header for AMD display PHY/DPCS registers. It is entirely C preprocessor data: no functions, structs, enums, inline helpers, or executable statements are defined here.

The visible range covers `DPCSSYS_CR2` lane and raw-lane field definitions. It starts inside the `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` register block and ends inside the `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` block. Within those boundaries it defines field shifts and masks for ASIC lane input/output, TX/RX power control, TX/RX calibration, CDR/VCO, RX adaptation and statistics, analog override/status registers, raw PCS transfer blocks, FSM fast-calibration/status registers, and the first RX IRQ status/clear/mask fields.

## APIs And Data Defined

- The public API is a set of `#define` macros named like `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`.
- The range contains 2,159 preprocessor definitions: 1,150 `__SHIFT` constants and 1,009 `_MASK` constants. The count difference is expected because the chunk begins and ends in the middle of register blocks.
- Shift constants encode bit positions in hexadecimal, commonly `0x0` through `0xf`.
- Mask constants encode bit coverage, usually as 16-bit `L` constants such as `0x0001L`, `0x00C0L`, or `0xF800L`.
- Register comments beginning with `//DPCSSYS_CR2_...` delimit generated register groups. These comments are not executable, but they are useful structure for the paired shift/mask definitions.

Major visible register families include:

- ASIC lane interface: `LANE_ASIC_IN`, `TX_ASIC_IN_*`, `TX_ASIC_OUT`, `RX_ASIC_IN_*`, `RX_ASIC_OUT_0`, RX EQ and RX CDR/VCO ASIC inputs.
- ASIC override registers: RX override output continuation, RX override input 6, TX override input/output continuation, and OCLA enable bits.
- TX power and calibration: TX P-state programming for P0/P0S/P1/P2, TX power-up timing, TX DCC CR-bank address/data, DAC control/range/select/ack/address, TX clock align, and TX LBERT control.
- RX power, calibration, and adaptation: RX P-states, RX power-up timing, VCO calibration control/time/status, CDR controls/status, DPLL frequency bounds, adaptation configuration, adaptation reset, equalizer status, DAC control selection, and CR-bank access.
- RX statistics: load value, data mask, match controls, stat controls, sample/count registers, calibration compensation clock control, and stat stop.
- MPHY and analog controls: RX PWM and termination controls, TX/RX analog override outputs, TX EQ override outputs, RX VCO/AFE/CTLE/scope/slicer/IQ/calibration controls, analog status, signal detect overrides, TX DCC DAC override outputs, and per-lane analog TX/RX test/measurement registers.
- Raw PCS transfer interface: TX/RX PCS override inputs, PCS inputs/outputs, RX adaptation ack/FOM, TX pre/main/post direction feedback, lane number, ATE override input, RX EQ delta/IQ overrides, TX/RX termination controls, and RX phase-2 calibration.
- Raw-lane FSM and IRQ controls: FSM override/status/monitoring, one-bit fast calibration gates, common calibration status, fast flag aggregation, CR locks, TX DCC flags/status, TX EQ update flag, RX IQ phase offset, RX IRQ status bits, RX IRQ clear bits, and the beginning of IRQ mask bits.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register access helpers and token-pasting register-list macros.

The hardware workflows represented by the fields do have sequencing implications in consumers:

1. DPCS register tables include the matching `dpcs_4_2_3_offset.h` addresses and this file's shift/mask definitions.
2. Register helper macros combine an address macro with a shift/mask pair to read, write, or update a field.
3. Higher-level display/link code can then drive lane reset, request/ack handshakes, rate/width/P-state changes, TX/RX enablement, VCO/CDR calibration, equalization/adaptation, test modes, and interrupt clear/mask handling.

Any bad shift or mask can redirect a field update within the correct register, so the indirect control-flow effect is hardware state corruption rather than ordinary C branching.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe bit-level state inside DPCS hardware registers.
- TX state covered here includes reset, invert, data enable, request, low-power disable, P-state, rate, width, MPLL selection, detect-RX request, disable, beacon, async TX, main/pre/post cursor values, power-up timing, clock alignment, LBERT, DCC DAC controls, analog TX overrides, termination codes, and DCC measurement controls.
- RX state covered here includes reset, invert, data enable, request, low-power disable, P-state, rate, width, adaptation AFE/DFE enable, CDR tracking/SSC, alignment, termination, EQ attenuation/gain/CTLE/DFE taps, VCO load/reference values, PWM/termination controls, VCO calibration, CDR/DPLL controls, adaptation configuration/status, slicer/DAC levels, statistics, analog RX overrides, signal detect, and IQ phase controls.
- Raw PCS/FSM state includes PCS override values and override-enable bits, PCS inputs/outputs, lane identity, ATE override controls, RX phase-2 calibration controls, fast calibration enables, common calibration done/init flags, CR locks, TX DCC state, and IRQ status/clear/mask bits.
- Reserved fields are explicitly named and masked. Consumers should preserve them unless hardware documentation says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes both `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
- The same resource file defines `DPCS_BASE__INST0_SEG*` base constants and builds DPCS register/mask lists through `DPCS_DCN31_REG_LIST(id)`, `DPCS_DCN31_MASK_SH_LIST(__SHIFT)`, and `DPCS_DCN31_MASK_SH_LIST(_MASK)`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`; for visible examples, it defines indexed addresses such as `ixDPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_IN_0` and `ixDPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`.
- Higher-level DPCS consumers live under AMD display link/resource code, especially DCN 3.1-style DIO/HPO/link encoder register-list and mask-list macros. This chunk supplies field positions; those consumers supply register instances and MMIO access flow.
- Neighbor generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` contain closely related field maps, but this file is the DPCS 4.2.3 contract used by DCN 3.1.6 resource code.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can make a register update touch the wrong hardware bit while still compiling cleanly.
- Shift and mask definitions must remain paired for each field. This range intentionally has incomplete pairs at both boundaries because it starts inside `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0` and ends before the rest of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`.
- The `DPCSSYS_CR2` prefix, register name, double-underscore field separator, and `__SHIFT`/`_MASK` suffixes are API, not formatting. Token-pasting consumers depend on exact spelling.
- Most masks are 16-bit even when similar DPCS 4.2.0 definitions use wider-looking zero-padded constants. Width/format changes should not be treated as semantic changes unless the numeric field coverage changes.
- Reserved masks are part of the hardware contract. Write helpers should avoid modifying reserved bits unless explicitly required by a documented workaround.
- Many override registers pair a value bit/field with an `*_OVRD_EN` bit. Programming an override value without its enable bit, or leaving an enable bit set unintentionally, can change PHY behavior during normal link training or power transitions.
- IRQ clear and IRQ mask registers are separate from IRQ status registers. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields can either miss events or suppress future events.
- Manual edits are high risk because the file is generated and broad. Regeneration from the authoritative register database is safer than local hand edits.

## Unresolved Cross-Chunk References

- Lines before 58402 contain the beginning of `DPCSSYS_CR2_LANEX_DIG_ASIC_RX_OVRD_OUT_0`, including earlier shift definitions for `ACK`, `ACK_OVRD_EN`, `ADAPT_STS`, `ADAPT_STS_OVRD_EN`, `RX_ASYNC_DATA`, and `RX_ASYNC_DATA_OVRD_EN`.
- Lines after 60825 contain the remainder of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK`, including more IRQ mask shifts, all visible masks for that register, and subsequent IRQ/PCS/FSM definitions.
- Absolute register addressing requires the companion offset header and DPCS base segment definitions; this chunk only defines field positions and masks.
- The actual runtime sequences for link training, power state transitions, RX adaptation, calibration, and interrupt handling are outside this chunk in AMD display resource, DIO, HPO, link encoder, and register-helper code.
- The generator input or hardware register database that explains reserved fields, analog tuning ranges, and lane/raw-lane block ordering is not visible in this requested range.
