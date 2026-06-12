# Chunk Research: chunk_eac7edc5e641_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 98927-101341

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header for the Synopsys `DWC_E12MP_PHY_X4_NS_X4_2` PCIe/PHY register map. It contains C preprocessor constants only: each visible hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro.

The range starts inside the `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` register's mask definitions, then covers the rest of RAWLANE1 receive/adaptation/control fields, complete RAWLANE2 and RAWLANE3 field groups, and the beginning of the shared `SUPX_DIG` group. It ends inside `SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, before all fields for that register are visible.

The chunk has 2,074 `#define` lines across 342 register-name groups. It has no include guard lines, structs, functions, enums, conditionals, or executable C.

## APIs And Data Defined

- The public API surface is generated macros named like `DWC_E12MP_PHY_X4_NS_X4_2_<block>__<field>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<block>__<field>_MASK`.
- All visible masks are 16-bit register masks with `L` suffixes, for example `0x0001L`, `0x00FFL`, `0x1FFFL`, `0xFC00L`, and `0xFFFFL`.
- The macros define field layout, not register offsets. Register addresses must come from the matching `nbio_6_1_offset.h` or other generated offset/base headers.
- RAWLANE1 coverage is partial in this chunk. Visible RAWLANE1 groups include AON DFE/AFE calibration offsets, RX phase adjustment, adaptation result fields, fast flags, IRQ status/clear/mask fields, PMA transfer controls, TX/RX control timing, and RX continuous-status bits.
- RAWLANE2 and RAWLANE3 repeat a lane-local register shape. Each has PCS transfer fields, FSM control/status/fast-path flags, AON calibration/adaptation fields, IRQ controls, PMA transfer fields, and TX/RX control fields.
- SUPX coverage begins at shared PHY-level fields: ID code words, reference clock override, MPLLA/MPLLB override inputs, supervisor override and ASIC input views, level override/input fields, analog override outputs/status, and part of the MPLLA power-control/timing block.

Major visible register families:

- `RAWLANE*_DIG_PCS_XF_*`: PCS-facing TX/RX request, reset, P-state, low-power detect, width, rate, MPLL selection/enable, adaptation, VCO/ref load, equalizer, ACK, FOM, and lane-number fields.
- `RAWLANE*_DIG_FSM_*`: per-lane firmware/FSM jump command control, memory address monitor, status monitor, fast-mode one-bit controls, and common calibration status.
- `RAWLANE*_DIG_AON_*`: always-on analog adaptation and calibration values, including IDAC/VDAC offsets, RX phase map/linear controls, MPLLA/MPLLB coarse tune results, RTUNE values, RX adaptation values, slicer controls, common calibration status, and eight `ADPT_CTL_*` 16-bit registers.
- `RAWLANE*_DIG_IRQ_CTL_*`: one-bit IRQ status registers for RX reset/request/rate/P-state/adaptation events, matching clear registers, and an IRQ mask register with six event mask bits.
- `RAWLANE*_DIG_PMA_XF_*`: PMA-facing lane/supervisor override and status fields, TX/RX request/reset override fields, PMA ACK bits, and lane RTUNE request.
- `RAWLANE*_DIG_TX_CTL_*` and `RAWLANE*_DIG_RX_CTL_*`: TX wait/clock controls and RX FSM/LOS/data-enable timing or continuous adaptation status.
- `SUPX_DIG_*`: shared reference clock, MPLLA/MPLLB clocking and spread-spectrum inputs, RTUNE/resume handshakes, ASIC input mirrors, analog override outputs, MPLL calibration/status, and threshold timer fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by driver code through preprocessor token pasting and register helper macros.

The typical consuming flow is:

1. NBIO or PCIe PHY code includes this shift/mask header with the matching offset header.
2. A register access helper reads or writes a 16-bit PHY register selected by an offset macro from another header.
3. The helper uses these `__SHIFT` and `_MASK` constants to pack or extract individual fields.
4. Hardware state changes happen through MMIO/register writes performed by the consumer, not by this header.

This chunk can still affect driver control indirectly. Incorrect masks or shifts can make later code poll the wrong DONE/ACK bit, clear the wrong IRQ bit, program a wrong lane rate/width/P-state field, or assert a wrong analog override.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to manipulate hardware state in RAWLANE1/2/3 and shared SUPX PHY registers.
- Lane-local state represented here includes RX/TX request/reset handshakes, P-state/rate/width settings, RX adaptation requests and results, DFE/AFE calibration values, CDR/VCO/ref-load values, common calibration status, IRQ status/clear/mask bits, and PMA/PCS ACK fields.
- Shared SUPX state represented here includes reference clock enable/divider/source/range/reset/bandgap controls, MPLLA/MPLLB enable/divider/multiplier/SSC/bandwidth controls, supervisor RTUNE/resume handshakes, RX VREF and TX VBOOST level controls, analog MPLL output/reset/calibration overrides, RTUNE override values, and MPLLA power FSM status/timing thresholds.
- Reserved fields are explicitly exposed as masks and shifts. Consumers should preserve them unless hardware documentation or generated programming sequences say otherwise.

## Dependencies

- This file depends on C preprocessor inclusion; it does not include other files in this slice.
- Address-level access depends on matching generated NBIO 6.1 offset/base definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Field use depends on AMDGPU/NBIO register helpers that combine register offsets with these shift/mask macros for MMIO or indirect PHY register access.
- The macro naming convention is part of the API. Register-table and field helper macros typically paste register and field tokens to form names with `__SHIFT` and `_MASK`.
- The field semantics are tied to the external ASIC register database/generator for `DWC_E12MP_PHY_X4_NS_X4_2`; this header is generated output rather than handwritten logic.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently program a different PHY field while still compiling cleanly.
- RAWLANE2 and RAWLANE3 are highly repetitive. Copy/paste or regeneration errors that mix lane numbers can compile but operate on the wrong lane.
- RAWLANE1 is only partially present in this chunk. It begins after earlier RAWLANE1 PCS/FSM/AON definitions, so chunk-local completeness checks must account for previous chunks.
- Many registers expose reserved high bits. Write paths should avoid using reserved masks as writable fields unless a generated sequence intentionally does so.
- IRQ clear/status/mask registers have similar names but different semantics. Mixing `*_IRQ`, `*_IRQ_CLR`, and `IRQ_MASK` fields could miss interrupts or clear latched events unexpectedly.
- Override fields often pair a value bit with an enable bit, such as reset/request overrides and analog override selectors. Programming value fields without corresponding enable fields may have no effect; programming enables with stale values can force unintended hardware state.
- Several status bits are likely polled by driver initialization or link-management paths, including `INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `CMNCAL_DONE`, `RT_ANA_COMP_RESULT`, `MPLL_CAL_RDY`, and ACK/status fields. Wrong masks can cause timeouts or false readiness.
- The chunk ends mid-register for the MPLLA FBCLK/FBDIGCLK timing threshold group. Any automated check for complete shift/mask pairs must include the next chunk.

## Unresolved Cross-Chunk References

- Lines before 98927 contain the start of `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` and earlier RAWLANE1 register groups; this chunk starts with only the tail mask lines for that register.
- Lines after 101341 contain the rest of `SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, including at least the reserved-field mask, and likely additional MPLLA SSC/timing fields.
- Register offsets and base-address mapping are outside this chunk, so absolute MMIO/PHY addresses cannot be resolved here.
- Consumer code paths that use these fields are outside this generated header; this chunk alone does not show which fields are read-only, write-only, write-one-to-clear, or sequence-sensitive.
- The authoritative generator/input database for NBIO 6.1 is not visible here, so field meanings beyond names and bit positions remain inferred from macro names.
