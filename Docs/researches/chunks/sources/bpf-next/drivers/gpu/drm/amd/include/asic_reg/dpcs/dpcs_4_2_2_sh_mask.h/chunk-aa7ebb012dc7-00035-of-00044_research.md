## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DPCS register bitfield header. It defines `#define` constants for register field shifts and masks, almost entirely in paired `__FIELD__SHIFT` and `__FIELD_MASK` form. The visible register families are all `DPCSSYS_CR3_*`, mostly lane-scoped digital/analog PHY control/status fields.

Important symbol groups visible here:

- `DPCSSYS_CR3_LANEX_DIG_*`: lane digital controls for ASIC RX/TX override, TX/RX power states, power-up timing, DCC DAC access, TX clock alignment, LBERT, RX VCO calibration, CDR, RX adaptation, RX stat counters, MPHY PWM/termination, and analog override outputs.
- `DPCSSYS_CR3_LANEX_ANA_*`: analog TX/RX controls and status, including TX power/clock/term/DCC/equalization, RX CDR/deserializer, slicer, power, signal detect, calibration, ATB measurement, and reserved registers.
- `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS transfer interface fields for TX/RX PCS inputs, overrides, acknowledgements, rate/width/P-state, adaptation, equalization, lane number, ATE overrides, and termination controls.
- `DPCSSYS_CR3_RAWLANEX_DIG_FSM_*`: FSM override/status/control flags, fast calibration/adaptation bypasses, lock bits, DCC flags/status, OCLA enables, and common-cal status.
- `DPCSSYS_CR3_RAWMEM_DIG_*`: raw ROM/RAM 16-bit `DATA` fields.

The constants are ABI/binary-tooling relevant because they encode hardware register layouts: masks such as `0x0000FFFFL`, `0x00008000L`, and field shifts from `0x0` through `0xf` define exact bit positions in 16-bit register windows. Consumers should combine these with register addresses from a companion offset/header file; this file only provides field layout metadata, not read/write logic.

Dependencies are preprocessor-only in this chunk: there are no includes, types, functions, or inline helpers visible. Integration is through C code or macros that use these names to pack/unpack register values, typically by shifting field values and applying masks.

Risks and gotchas:

- The chunk starts and ends mid-file, so surrounding include guards, register addresses, and neighboring definitions are not visible.
- Many fields are named `RESERVED`, `NC*`, or `RSVD*`; software should avoid writing nonzero values unless required by documented hardware programming sequences.
- Several names appear mechanically generated and include spelling quirks, e.g. `ORVD`, `TRESH`, `ASM1_DON`; callers must use exact macro names rather than “corrected” spellings.
- Field widths vary even within similar register families; for example TX/RX P-state fields use different bit allocations, and some P2 fields add `ALLOW_VBOOST`.
- Override registers commonly pair value bits with `_OVRD_EN` bits. Setting a value without the enable bit may have no effect; setting enable bits accidentally can force PHY behavior.
- Status and control names are interleaved. `*_STAT*`, `*_ACK`, `*_DONE`, and `*_RESULT` fields should be treated differently from writable override/configuration fields.

Study notes: read the macro names hierarchically: `DPCSSYS_CR3` identifies the block, `LANEX`/`RAWLANEX` the lane scope, `DIG`/`ANA` the domain, then the sub-block (`RX_PWRCTL`, `RX_ADPTCTL`, `FSM`, etc.), register, and field. Most register definitions are 16-bit wide, and the mask suffix is the authoritative field width.
