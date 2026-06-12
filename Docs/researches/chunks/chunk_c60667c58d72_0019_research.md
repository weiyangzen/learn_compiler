# Chunk Research: chunk_c60667c58d72_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 42974-45356

## Scope

This chunk is a generated-style C preprocessor register bitfield header segment for AMD DPCS 4.2.0 register masks and shifts. It contains 2,131 `#define` entries: 1,064 `__SHIFT` constants and 1,067 `_MASK` constants. The chunk starts in the middle of the `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2` register field group and ends in the middle of `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2`.

The declarations are compile-time API exports only. There are no C functions, types, variables, inline helpers, conditionals, or runtime initialization paths in this chunk.

## API Surface

The visible API consists of macro names following the convention:

- `DPCSSYS_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_<block>_<register>__<field>_MASK`

The macros expose bit positions and bit masks for callers that compose, extract, or update hardware register fields. Values are mostly 16-bit field masks written as long integer constants, commonly with reserved upper byte fields such as `RESERVED_15_8_MASK 0x0000FF00L`.

Major visible register areas include:

- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: lane analog override and measurement fields for TX/RX signal detect, DCC DAC, TX power, alternate bus, ATB, clock, termination, miscellaneous, and reserved registers.
- `DPCSSYS_CR1_LANEX_ANA_RX_*`: RX clock, CDR/deserializer, slicer control, power control, squelch, calibration, ATB measurement, and reserved fields.
- `DPCSSYS_CR1_RAWMEM_*`: raw memory ROM/RAM identifier fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS interface fields for TX/RX override inputs and outputs, PCS inputs, adaptation acknowledgements, figure-of-merit values, TX pre/main/post cursor controls, lane number, ATE override, RX EQ override, phase-2 calibration, and TX/RX termination controls.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: FSM override/status, fast calibration/adaptation sequences, PLL/RCAL status, flags, locks, DCC status, OCLA, and TX EQ update status fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: interrupt status, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, and TX reset/request events.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and input fields, lane rtune, MPHY, and RX adaptation output fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM controls, clock controls, continuous status, LOS mask, data enable override, and OCLA fields.
- `DPCSSYS_CR2_SUP_DIG_*`: supervisor digital ID, refclk override, MPLLA/MPLLB div and HDMI clock overrides, PLL override inputs, spread-spectrum peak/stepsize fields, charge pump override fields, supervisor override output, level override, ASIC input mirrors, bandgap, and PLL charge pump ASIC input fields.
- `DPCSSYS_CR2_SUP_ANA_*`: supervisor analog prescaler, rtune, bandgap, switch power measurement, MPLLA analog miscellaneous/override/ATB/control/reserved fields, and the beginning of MPLLB analog miscellaneous/override/ATB/control fields.

## Control Flow

There is no executable control flow. The only ordering is textual grouping by register comment headers. Each register group generally lists all `__SHIFT` macros first, then the matching `_MASK` macros for the same fields. Consumers are expected to use these constants with register access helpers elsewhere in the AMDGPU DRM driver tree.

One structural transition is visible at line 44521:

- `addressBlock: dpcssys_cr2_rdpcstxcrind`

Before that comment, the macros belong to `CR1` lane/raw lane register groups. After it, the macros belong to `CR2` supervisor digital and analog register groups.

## State

This chunk does not own mutable software state. It describes hardware register layout state: bit positions, field widths, reserved regions, override enables, calibration knobs, measurement selectors, interrupt state bits, and ASIC input mirror fields.

State categories represented by field names include:

- Override enable/state pairs such as `*_OVRD_EN`, `ovrd_*`, and corresponding `*_reg` fields.
- TX/RX calibration and adaptation state, including DCC calibration, RX AFE/DFE/IQ calibration, RX phase calibration, and continuous calibration/adaptation flags.
- PLL and supervisor state for MPLLA/MPLLB, including spread-spectrum controls, charge-pump controls, lock indicators, reset/calibration enables, ATB measurement selectors, and analog control registers.
- Interrupt status, clear, and mask state for lane and TX/RX events.
- Reserved fields that must be preserved or avoided by writers unless hardware documentation says otherwise.

## Dependencies

The chunk depends on C preprocessor inclusion semantics and the surrounding generated header contract. It does not include other files in this range and does not reference symbols defined outside the macros themselves.

Practical consumers depend on paired address-definition headers and register access helpers outside this chunk. This file supplies only masks and shifts, not register offsets, read/write functions, field packing helpers, or hardware sequencing rules.

## Risks

- The chunk begins and ends mid-register group. A per-file merge must reconcile adjacent chunks to avoid treating incomplete boundary groups as complete register definitions.
- Because these macros are generated hardware definitions, manual edits risk silent bitfield corruption. A wrong mask or shift can cause incorrect register programming, broken link training, bad calibration, missed interrupts, or writes into reserved bits.
- Many fields are reserved or hardware test/override controls. Callers must avoid changing reserved bits and should use read-modify-write patterns where appropriate.
- The API is macro-only and untyped. The compiler cannot validate that a mask is used with the intended register or that a shifted value fits within the mask.
- Repeated naming patterns across `MPLLA` and `MPLLB`, and across override/input/output groups, make copy/paste mistakes hard to spot in review.

## Unresolved Cross-Chunk References

- The opening lines are the tail of `DPCSSYS_CR1_LANEX_DIG_ANA_SIGDET_OVRD_OUT_2`; earlier shift definitions and the register header comment are outside this chunk.
- The closing lines contain only `DPCSSYS_CR2_SUP_ANA_MPLLB_CTR2__ctr_regs_pll__SHIFT` and `RESERVED_15_8__SHIFT`; the matching masks and likely later MPLLB analog control groups continue in the next chunk.
- Register offset definitions, include guards, generated-file provenance, and any top-level comments are outside this chunk.
- Consumers that use these masks and shifts are not visible here, so actual runtime access patterns, locking, sequencing, and validation must be resolved from other AMDGPU DPCS source files.
