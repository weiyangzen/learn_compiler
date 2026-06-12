# Chunk Research: chunk_d30261a7ba43_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 7281-9693

## Scope

This chunk is a slice of a generated AMD DPCS 4.2.3 register shift/mask header. It contains preprocessor constants only: no functions, structs, enums, storage, or executable C control flow. The visible API is a large set of `#define` symbols that describe bit positions (`__SHIFT`) and already-shifted masks (`_MASK`) for DPCS CR0 lane register fields.

The range contains 2,175 visible `#define` entries across 238 visible register-comment groups. It starts inside the `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` register group and ends inside the `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` group, so both chunk boundaries split register definitions.

## API Surface

The exported API is macro-only. Consumers are expected to pair these field macros with the matching DPCS 4.2.3 register-address/offset definitions, especially the sibling `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.

The naming convention is consistent:

- `REGISTER__FIELD__SHIFT` gives the low-bit position for `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-shifted field mask.
- Register names are grouped by comment lines such as `//DPCSSYS_CR0_LANE1_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Most fields in this slice are 16-bit CR-lane fields using masks within `0x0000FFFFL`; reserved fields are also exposed as masks.

Visible register families:

- Tail of CR0 lane0 analog TX output state: TX termination code override, termination update clocking, TX equalization override, TX analog status, DCC DAC override, and analog TX measurement/power/ATB/misc/reserved controls.
- CR0 lane1 ASIC-facing lane/TX/RX override and ASIC input/output views.
- CR0 lane1 TX power-control, DCC DAC, TX clock-align, and TX LBERT controls.
- CR0 lane1 RX power-control, VCO calibration, CDR/DPLL, adaptation-control, statistic, LBERT, MPHY, digital-to-analog override, analog RX/TX control/status, signal-detect, and raw analog RX/TX register fields.
- Start of CR0 lane2 ASIC-facing lane/TX/RX override fields.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generator order:

1. Emit a register-name comment.
2. Emit that register's `__SHIFT` macros.
3. Emit corresponding `_MASK` macros.
4. Continue to the next register group.

Runtime behavior is external. Driver code uses these constants with register read/modify/write helpers and with address macros from offset headers. This chunk does not say whether a field is read-only status, write-only override, self-clearing, latch-on-read, or timing-sensitive.

## State And Register Groups

Lines 7281-7523 finish lane0 analog TX definitions. The chunk begins after `TX_TERM_CODE__SHIFT` for `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT`, then continues through lane0 TX termination clock, equalization override words, analog status, DCC DAC override, TX secondary override, and analog TX measurement/power/alternate-bus/ATB/DCC/term/misc/reserved fields.

Lines 7524-7995 define lane1 ASIC override and observed-state fields. These include lane loopback/enable inputs, TX override inputs for request, pstate, rate, width, MPLLB selection, data enable, cursor/equalization settings, clock ready, detect RX request, invert, LPD, DC coupling, FIFO, MPHY mode, reset, TX acknowledgements, RX request/data/pstate/rate/width, CDR/alignment/disable controls, RX equalization override, ASIC input views, CDR/VCO ASIC values, RX/TX override extensions, and OCLA selection.

Lines 7996-8182 define lane1 TX power and test controls. Per-state TX power-control registers `P0`, `P0S`, `P1`, and `P2` expose main/pre/post cursor, enable, rate, width, MPLLB, VREG bypass, MPHY mode, DC coupling, TX term, and reserved fields. The following TX power-up timing registers expose timing counters, stable intervals, DCC DAC CR-bank access, DAC control/range/select/ack/address, TX clock alignment, and LBERT controls.

Lines 8183-8417 define lane1 RX power, calibration, and LBERT/status fields. RX power states `P0`, `P0S`, `P1`, and `P2` include RX request, data enable, pstate, rate, width, RX reference load, VCO load, CDR tracking, SSC, alignment, clock shift, disable, and reserved fields. VCO calibration registers expose calibration enable/reset/range/mode, update, VCO/reference load values, tracking, timing, and status. The range also includes XAUI comma mask and RX LBERT control/error fields.

Lines 8423-8896 define lane1 RX CDR, DPLL, adaptation, and statistic controls. These cover CDR SSC/rate/track controls, frequency values and bounds, adaptation configuration registers, reset sequencing, ATT/VGA/CTLE/DFE status, slicer and VDAC offsets, DAC selector fields, CR-bank access, statistic match controls, sample/counter registers, calibration compare clock, and statistic stop.

Lines 8897-9427 define lane1 MPHY and digital analog bridge fields. This includes MPHY RX PWM/termination/stable counters, digital analog TX override/status/equalization/DCC fields, analog RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/status/termination/MPHY/signal-detect controls, and analog TX measurement/power/ATB/DCC/term/misc/reserved fields.

Lines 9428-9555 define lane1 raw analog RX fields. These include RX clock, CDR/deserializer, slicer, power, squelch, calibration, ATB/regref/measurement/force, and reserved fields.

Lines 9556-9693 begin lane2 ASIC override definitions. Complete groups are present for lane override and TX override registers through `DPCSSYS_CR0_LANE2_DIG_ASIC_TX_OVRD_OUT`. The final visible group, `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0`, is incomplete because its remaining masks continue after this range.

## Dependencies

- The sibling DPCS 4.2.3 offset header is needed to map these field macros to concrete register addresses.
- AMD DRM register access helpers elsewhere in the driver are needed to apply masks and shifts safely to hardware registers.
- The enclosing file prologue, include guard, address-block comments, and later `#endif` are outside this chunk.
- Field semantics depend on AMD's DPCS 4.2.3 hardware specification. Names expose useful hints such as `REQ`, `PSTATE`, `RATE`, `WIDTH`, `MPLL`, `CDR`, `DPLL`, `VCO`, `DFE`, `CTLE`, `LBERT`, `ATB`, and `DCC`, but valid values, units, sequencing rules, and side effects are not defined here.
- Related generated headers for other DPCS revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h`, contain similar symbols but are separate ASIC/IP contracts and should not be treated as interchangeable.

## Risks And Edge Cases

- Boundary risk: line 7281 starts after `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT__TX_TERM_CODE__SHIFT` on line 7280. A chunk-only parser will see that first register group as incomplete.
- Boundary risk: line 9693 stops at `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0__PSTATE_MASK`; the remaining masks for pstate override, rate, width, and reserved bits continue after this chunk.
- Generated-header drift risk: masks and shifts compile as constants even if wrong. Any mismatch with the offset header, generated register database, or hardware spec can cause silent hardware misprogramming.
- Reserved-bit risk: many `RESERVED_*` fields are exposed. Callers should generally preserve or avoid reserved bits unless a hardware sequence explicitly requires writing them.
- Lane-copy risk: lane0, lane1, and lane2 field names are highly repetitive. Downstream copy/paste errors can select the right field shape for the wrong lane.
- Override/state risk: many pairs follow a value plus `*_OVRD_EN` pattern. Setting a value without the corresponding override enable, or leaving override enables asserted after calibration, can change hardware behavior in ways not visible from this header.
- Width/sign risk: masks use `L` integer suffixes and are mostly 16-bit in this chunk. Consumers should still use the driver's established register types and helpers rather than assuming plain signed `int` behavior.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `DPCSSYS_CR0_LANE0_DIG_ANA_TX_TERM_CODE_OVRD_OUT` group, including the missing `TX_TERM_CODE__SHIFT` line and the preceding lane0 analog TX override output definitions.
- Next chunk context is needed to complete `DPCSSYS_CR0_LANE2_DIG_ASIC_RX_OVRD_IN_0` and to describe the rest of lane2 RX override, ASIC, power, analog, and status fields.
- Whole-file context is needed to confirm the file-level address-block sequence, include guard, and final header closure.
- Integration context is outside this chunk: actual read/write users, field access macros, and hardware sequencing live elsewhere in AMD DRM driver code and cannot be inferred from these definitions alone.
