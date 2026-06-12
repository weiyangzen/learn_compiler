# Chunk Research: chunk_1b15ffad3d1d_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 89972-92425

## Scope

This chunk is a generated AMD DPCS 4.2.3 shift/mask header slice for `DPCSSYS_CR4` DisplayPort PHY register fields. It contains C preprocessor constants only: register comment markers followed by `__SHIFT` and `_MASK` macros for bit positions and bit ranges. There are no functions, structs, enums, storage definitions, executable statements, or include-guard transitions in this range.

The slice starts in the tail of the `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP` group, continues through the remaining raw lane 2 digital FSM/IRQ/PMA/TX/RX/PCS groups, covers a large raw lane 3 digital PCS/FSM/IRQ/PMA/TX/RX region, then enters always-on lane register views for `RAWAONLANE0` and the beginning of `RAWAONLANE1`. It ends inside the `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` group, so that register's masks continue after this chunk.

The requested line range contains 2,124 `#define` directives and 330 register comment groups. Of the defines, 1,090 are `__SHIFT` macros and 1,034 are `_MASK` macros.

## APIs And Data Defined

- The exported API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- These macros describe bitfield packing and extraction for indexed DPCS registers. They are intended to be used with matching register-address macros from `dpcs_4_2_3_offset.h`, for example `ixDPCSSYS_CR4_RAWLANE2_*`, `ixDPCSSYS_CR4_RAWLANE3_*`, and `ixDPCSSYS_CR4_RAWAONLANE*_*`.
- Most visible fields describe 16-bit register layouts, with masks expressed as hexadecimal constants ending in `L`. Some earlier file regions use wider display register fields, but this chunk's raw lane and always-on lane groups are mostly 16-bit CR register fields.
- Reserved fields are explicit generated API entries, for example `RESERVED_15_1`, `RESERVED_15_2`, `RESERVED_15_8`, and `RESERVED_15_15`. They document occupied or unused bit ranges but do not supply access policy.

Major macro families visible in this chunk:

- Raw lane 2 FSM and fast-calibration controls: fast RX VCO wait/calibration, common MPLL/RCAL status, continuous RX calibration/adaptation flags, packed fast flags, CR register/memory locks, TX DCC flags/status, OCLA enables, TX EQ update flag, and RX IQ phase offset.
- Raw lane 2 IRQ controls: reset-return request; RX reset/request/rate/P-state/adapt request/adapt disable IRQ flags and clear bits; packed IRQ masks; lane transceiver mode, phase-2 calibration, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request IRQ/clear fields.
- Raw lane 2 PMA transfer/override bridge: lane override input/output, supervisor override/input, TX override output, RX override output/input, lane retune control, MPHY override input/output, and RX adaptation override output. These fields include TX/RX reset, request/ack, rate, P-state, polarity, loopback, DCC, adaptation, EQ, signal-detect, and MPHY handoff bits.
- Raw lane 2 TX/RX control and PCS transfer fields: TX FSM and clock control, TX DCC continuous status, OCLA/UPCS OCLA, RX FSM/LOS/data-enable controls, RX off-cancel/adaptation status, ATE RX/TX override inputs, master MPLL loop, and the tail of PCS TX override input groups.
- Raw lane 3 PCS transfer fields: TX override inputs/outputs and TX PCS inputs; RX override inputs/outputs and RX PCS inputs/outputs; RX adaptation ack/FOM; RX TXPRE/TXMAIN/TXPOST direction fields; lane number and reserved register views; ATE override input; RX EQ delta/IQ override; TX/RX termination override/input; and RX phase-2 calibration.
- Raw lane 3 FSM, IRQ, PMA, TX, RX, and PCS families: these largely mirror lane 2 but include the earlier lane 3 PCS fields that began before its FSM block in this chunk.
- Always-on lane 0 digital register views: AFE IDAC offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE taps, DFE VDAC/reference offsets, RX phase adjust/map, MPLL coarse tune, initial power-up status, fast flags, slicer controls, lane common calibration status, generic adaptation controls 0-7, MPLL disable, lane transceiver mode, LOS and signal-detect filters, RX override outputs, RX DCC calibration code groups, TX DCC bank/control, MPLL bandgap control, signal-detect override/input, firmware configuration, and TX DCC configuration.
- Always-on lane 1 beginning: the same AFE/RX-adaptation/DFE/MPLL/fast-flag/adaptation-control pattern as lane 0 through the first part of `FAST_FLAGS_2`.

Representative field patterns:

- Single-bit control or status groups use a field at shift `0x0` plus a high reserved mask, such as `FAST_RX_VCO_WAIT`, `RX_REQ`, `TX_REQ`, `RX_ADAPT_DONE`, or `LANE_MPLLA_DISABLE`.
- Packed status/control groups aggregate many single-bit flags, such as `DIG_FSM_FAST_FLAGS`, `DIG_IRQ_CTL_IRQ_MASK`, `DIG_FAST_FLAGS`, and `DIG_FAST_FLAGS_2`.
- Multi-bit analog/adaptation values use contiguous low masks, such as 8-bit `*_IDAC_OFST`, `*_VDAC_OFST`, `*_REF_LVL`, `*_ADPT_ATT`, 10-bit `VGA_ADPT_VAL`, split CTLE boost/pole fields, and 12- or 13-bit DFE tap values.
- Full-width register payloads use `VAL_MASK 0xFFFFL`, for example `DPCSSYS_CR4_RAWAONLANE0_DIG_ADPT_CTL_0` through `_7` and their lane 1 counterparts.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is compile-time macro expansion by AMD display register helper code:

1. A consumer includes the matching DPCS offset header and this shift/mask header for ASIC register version 4.2.3.
2. Register helper macros select an indexed register address from `dpcs_4_2_3_offset.h`.
3. Field helper macros combine a register name with this chunk's `__SHIFT` and `_MASK` symbols to compose write values, isolate read fields, or perform read-modify-write updates.
4. The resulting indexed MMIO operation programs or observes DPCS raw lane and always-on lane hardware state.

Incorrect constants in this chunk affect control flow only indirectly. A wrong shift or mask can make the consumer write the wrong bit, preserve the wrong reserved range, poll the wrong status flag, or report an incorrect calibration/status value.

## State And Data Effects

- This header does not mutate software state by itself.
- The constants describe mutable hardware state for CR4 raw lanes and always-on lane views: PHY reset/request/ack handshakes, RX/TX P-state transitions, fast calibration, continuous calibration, DCC, VCO/MPLL/RCAL common calibration, CDR/phase and IQ controls, loopback, LOS/signal-detect, RX adaptation, TX equalization, and diagnostic observation.
- IRQ-related macros describe stateful interrupt pending, clear, and mask registers. The header does not encode whether a clear field is write-one-to-clear, self-clearing, or level-sensitive.
- Override families encode value and enable paths across PMA/PCS/ASIC-like transfer registers. The macros do not enforce sequencing between override value fields and corresponding enable/ack/status bits.
- Always-on lane fields expose retained or low-power lane state such as adaptation results, calibration codes, signal-detect configuration, firmware configuration bits, MPLL disable status, and coarse tune values.
- Status-looking fields include suffixes such as `*_STATUS`, `*_DONE`, `*_ACK`, `*_FOM`, `*_IN`, `*_OUT`, `*_PMA_IN`, `*_PCS_IN`, and `*_OVRD_OUT`; write-looking fields include `*_OVRD_IN`, `*_IRQ_CLR`, `*_MASK`, `*_CTL`, `*_CONFIG`, `*_DISABLE`, `*_BANK_ADDR`, and `*_BANK_DATA`. The header itself does not encode access permissions.

## Dependencies

- The direct include site visible in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
- The address/index side of this macro API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`.
- Runtime use depends on AMD display/DC register helper infrastructure that token-pastes register and field names, applies masks/shifts, and performs indexed DPCS register access.
- Semantic correctness depends on the external AMD hardware register database or generator that produced this header. This chunk supplies names, shifts, and masks only; it does not include reset values, field enumerations, legal ranges, timing requirements, access type, or programming sequences.
- Sibling generated revisions such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and their offset headers provide cross-version comparison points but are not authoritative for this 4.2.3 slice.

## Risks And Invariants

- Numeric fidelity is the critical invariant. These macros are hardware ABI data; a one-bit typo can silently misprogram a PHY lane or break polling of link-training/calibration status.
- Each non-reserved field generally needs a matching `__SHIFT` and `_MASK` macro with the same register and field prefix. This chunk intentionally has more shifts than masks because some generated `DATA`/full payload fields are represented by a shift plus only reserved masks, or by field names whose writable data mask is omitted in the generated layout.
- Register prefixes are part of the contract. Confusing `RAWLANE2`, `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, `DIG_FSM`, `DIG_IRQ_CTL`, `DIG_PMA_XF`, `DIG_PCS_XF`, `DIG_TX_CTL`, `DIG_RX_CTL`, or `CR4` can compile if a similarly named macro exists but target a different lane/block.
- Reserved and not-currently-documented bit ranges should be preserved by callers unless the hardware specification explicitly says otherwise. Many groups reserve most high bits, for example `RESERVED_15_1`, `RESERVED_15_8`, or `RESERVED_15_15`.
- IRQ clear and mask fields are behavior-sensitive. Misusing `*_IRQ_CLR` or `*_IRQ_MSK` fields can lose lane events, leave events stuck pending, or suppress required link/power/adaptation notifications.
- Override and calibration fields are high-risk because they can alter PHY electrical behavior: RX/TX reset, loopback, P-state, power-up, DCC calibration, VCO/MPLL/RCAL, RX adaptation, CTLE/DFE, signal-detect, TX EQ, termination, and MPLL disable settings.
- The chunk crosses lane boundaries and ends mid-register. Any automated parser or merged report must carry context across the previous and next chunks to avoid treating partial groups as complete.
- The file is generated and oversized. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the silicon register source.

## Unresolved Cross-Chunk References

- Lines before 89972 contain the beginning of `DPCSSYS_CR4_RAWLANE2_DIG_FSM_FAST_RX_PWRUP` and earlier raw lane 2 FSM fields, including fast RX startup/adaptation/calibration groups.
- Lines after 92425 continue `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` masks and then proceed into the rest of always-on lane 1 register views.
- Offset/address definitions are outside this chunk in `dpcs_4_2_3_offset.h`.
- Runtime programming sequences for fast/continuous RX calibration, IRQ handling, PMA/PCS overrides, TX/RX reset handshakes, P-state changes, DCC/VCO/MPLL/RCAL calibration, RX adaptation, signal-detect, and firmware configuration are implemented outside this generated header.
- Access permissions, reset values, sticky/self-clearing behavior, write-one-to-clear behavior, valid encodings, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.
