# Chunk Research: chunk_3d2b0033bce5_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 132177-134582

## Scope

This chunk is a slice of the generated DCN 4.1.0 shift/mask register header. It defines C preprocessor constants for bit positions and bit masks in `DPCSSYS_CR3_*` registers. The range is data-only: there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The chunk begins inside the `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` register definition, containing only its trailing mask macros. It then covers the remainder of lane 2 analog TX/RX bitfields, a large lane 3 digital/analog register block, common raw CR3 controls, raw lane 0 PCS transfer and FSM controls, and the first raw lane 0 IRQ status bits through `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_RATE_IRQ`. The next IRQ fields continue outside this requested range.

## APIs And Data Defined

The visible API is a generated set of `#define` constants with names shaped as:

- `DPCSSYS_CR3_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR3_<block>_<register>__<field>_MASK`

Consumers use the `__SHIFT` constants to position field values and the `_MASK` constants to isolate or update bit ranges in the corresponding MMIO register. Most visible registers are 16-bit field layouts: low bits define active control/status fields and high bits are frequently `RESERVED_*`, `NC*`, or full-width payload fields such as `0xFFFFL`.

Major visible register families are:

- `DPCSSYS_CR3_LANE2_ANA_TX_*`: analog TX measurement, DCC DAC, termination-code, clock override, miscellaneous drive controls, mux selection, voltage-regulator, and reserved fields.
- `DPCSSYS_CR3_LANE2_ANA_RX_*`: analog RX clock/CDR, slicer, power, signal detect, calibration, ATB measurement, VDAC range, and RX regulator controls.
- `DPCSSYS_CR3_LANE3_DIG_ASIC_*`: lane/ASIC override and observed input/output signals for TX and RX controls.
- `DPCSSYS_CR3_LANE3_DIG_TX_PWRCTL_*`: TX power-state fields for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing fields, and DCC DAC request/ack/address/bank controls.
- `DPCSSYS_CR3_LANE3_DIG_RX_STAT_*`: RX statistic loader, data mask, pattern-match controls, statistic source/shift controls, counters, stop control, and compensation clock control.
- `DPCSSYS_CR3_LANE3_DIG_ANA_*` and `DPCSSYS_CR3_LANE3_ANA_TX_*`: digital-to-analog TX override outputs, TX equalization override outputs, status, DCC DAC override output fields, analog TX measurement, power override, ATB, DCC, term-code, clock, mux, regulator, and reserved fields.
- `DPCSSYS_CR3_RAWCMN_DIG_*`: common raw CR3 controls for MPLLA/MPLLB overrides, SSC, lane FSM operation extension, MPLL state, TX calibration code, SRAM init status, OCLA, support analog overrides, firmware/PCS ID codes, always-on RTUNE values, power-gating, support override, VREF status, reset handshakes, and miscellaneous common config.
- `DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS TX/RX override inputs, PCS input/output fields, RX adaptation acknowledge/FOM, directed TX pre/main/post controls, lane number, ATE override fields, RX equalization overrides, termination controls, and phase-2 calibration.
- `DPCSSYS_CR3_RAWLANE0_DIG_FSM_*`: raw lane 0 FSM override/status monitoring, fast RX/TX calibration/adaptation bits, common calibration status, fast flag aggregation, CR lock, TX DCC flags/status, OCLA, TX equalization update flag, RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_*`: first raw lane 0 IRQ request/status definitions for reset return request, RX reset, RX request, and RX rate IRQ.

The chunk contains 234 register-comment markers and over two thousand `#define` lines. The exact macro count is skewed by chunk boundaries and by fields whose names contain mask-like words, but the practical pattern is paired shift/mask definitions for each named field.

## Control Flow

There is no direct runtime control flow in this chunk. Its constants affect control flow indirectly through display-driver MMIO helpers that include this header and use token-pasted register/field names to build read-modify-write operations.

The typical consuming flow is:

1. A DCN 4.1.0 source file includes this generated `*_sh_mask.h` header together with the matching offset/header definitions.
2. Driver register tables or helper macros select a register name and field name.
3. The helper uses the field's `_MASK` and `__SHIFT` constants to clear, set, encode, or decode that bitfield.
4. The resulting value is written to or read from DPCSSYS CR3 MMIO registers controlling PHY lane, analog, PCS, FSM, calibration, power, status, or IRQ behavior.

Because the data is compile-time only, there are no local error paths. A bad macro value would instead alter later hardware programming by targeting the wrong bits.

## State And Data Effects

This chunk has no mutable C state. Its state effects are entirely on hardware state through consumers.

The bitfields describe controls and status for:

- Lane 2 analog TX/RX measurement and calibration state, including ATB selection, DCC DAC control, term-code updates, clock and word-clock enables, RX CDR/VCO/regulator settings, signal-detect, power controls, VDAC ranges, and calibration done/override fields.
- Lane 3 TX/RX override state crossing between ASIC-facing digital controls and analog-facing PHY controls.
- Lane 3 TX power-state sequencing and DCC DAC handshakes, including request, update, setup/hold/pulse extension, acknowledge, address, and bank fields.
- RX statistic and pattern-match state used for diagnostics, correlation/statistic collection, counter snapshots, masks, source selection, and stop/start controls.
- Common CR3 PLL, SSC, power-gating, reset, support, SRAM, firmware-ID, RTUNE, and VREF state.
- Raw lane 0 PCS transfer controls and FSM calibration/adaptation status for startup, continuous calibration/adaptation, DCC, VCO, IQ, AFE, DFE, receiver power-up, TX common-mode, TX RX-detect, and lock/state-monitoring flows.
- Raw lane 0 IRQ status/request bits for reset and RX events.

Many registers use explicit override-enable and override-value pairs. Those fields are a key invariant for consumers: setting a value bit without its corresponding override-enable bit usually should not force hardware behavior.

## Dependencies

- This header depends on the matching DCN 4.1.0 offset/address definitions for the actual register addresses. This chunk defines only field masks and shifts.
- It is part of the AMDGPU DRM display register-map layer under `drivers/gpu/drm/amd/include/asic_reg/dcn`; generated DCN display code and PHY/link programming code consume these macros through register-table and bitfield helper macros.
- Consumers likely include display-core PHY, link encoder, AUX/DP, power, calibration, or diagnostic code that references `DPCSSYS_CR3_*` names. The chunk itself does not show those call sites.
- Naming consistency with adjacent generated ASIC headers is a dependency. Token-pasting access macros require exact register and field spellings such as `DPCSSYS_CR3_RAWLANE0_DIG_FSM_FAST_FLAGS__RX_FAST_VREF_CAL_MASK`.
- The hardware specification or generator database is an external dependency for the numeric truth of each shift and mask. The source file does not explain field semantics beyond macro names.

## Risks And Invariants

- The highest-risk invariant is numeric fidelity. Changing a shift or mask can silently program the wrong hardware bits while still compiling.
- Register and field names are part of the driver API. Renaming or reordering suffixes can break token-pasting users even when numeric values are unchanged.
- Reserved and `NC*` masks must be preserved. Consumers performing read-modify-write operations rely on masks not crossing into reserved bits unless the hardware contract explicitly permits it.
- Override-enable/value pairs must remain paired and correctly positioned. This chunk has many `*_OVRD_*`, `OVERRIDE_*`, `*_OVRD_EN`, and `*_OVRD_VAL` fields across lane 2, lane 3, common, PCS, and FSM blocks.
- Lane prefixes are semantically important. This chunk mixes `LANE2`, `LANE3`, `RAWCMN`, and `RAWLANE0`; copy/paste errors between similarly named lane blocks would compile but target the wrong PHY lane or common register block.
- Several fields are full-width payload or counter fields (`0xFFFFL`, `0x7FFFL`, etc.), while many others are single-bit flags. Update helpers must encode values with the matching mask width, not assume all fields are booleans.
- The chunk is not standalone. It starts after the `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` shift definitions and ends before the remaining raw lane 0 IRQ definitions.

## Unresolved Cross-Chunk References

- Lines before 132177 contain the start of `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`, including its register comment and shift definitions for the masks visible at this chunk's first lines.
- Lines after 134582 continue the raw lane 0 IRQ-control block, starting with `DPCSSYS_CR3_RAWLANE0_DIG_IRQ_CTL_RX_PSTATE_IRQ` and later IRQ clear/status definitions.
- The matching DCN 4.1.0 register offset header is required to map these field masks to concrete MMIO addresses.
- The driver code that interprets lane 2/lane 3/raw-lane/common CR3 fields is outside this chunk, so read/write ordering, locking, polling, and hardware sequencing cannot be verified here.
- The generator input or hardware register specification is not present in this chunk; reasons for reserved gaps, field widths, and lane/raw-lane naming boundaries remain external.
