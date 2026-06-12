# Chunk Research: chunk_193e68e2e165_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 102766-105169

## Scope

This chunk is a generated bitfield slice from the DCN 3.2.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P1` register, containing only the final mask definitions for P1 RX digital clock, DFE, bypass slicer, and reserved bits. It then covers a large contiguous set of `C20_PHY_CR1_LANE3` RX PHY bitfield definitions and transitions at line 104301 into `C20_PHY_CR1_RAWLANE0` TX/RX PCS/FW/PMA/IRQ bitfields. The range ends inside `C20_PHY_CR1_RAWLANE0_DIG_RX_IRQ_CTL_IRQ_MASK`, after the `RX_MARGIN_IQ_START_IRQ_MSK` shift and before the remaining shifts and all masks for that register.

This requested range contains 2,404 lines, 2,159 `#define` lines, and 246 visible register comment blocks.

## APIs And Data Defined

- The public API surface is generated `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the low bit position of a hardware field, usually in a 16-bit register.
- `_MASK` constants give the corresponding bitmask, using `L`-suffixed hexadecimal constants.
- Field names include both active hardware controls and explicit reserved fields such as `RESERVED_15_14`, `RESERVED_15_9`, and `RESERVED_15_0`. Reserved masks are part of the generated API and help consumers preserve unknown bits during read-modify-write operations.

Major visible register families:

- `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_*`: RX power-state P2, power-up timing, RX control, and RX power-state status.
- `C20_PHY_CR1_LANE3_DIG_RX_VCOCAL_*`: RX VCO calibration controls, calibration timing, and VCO status/final counter fields.
- `C20_PHY_CR1_LANE3_DIG_RX_LBERT_*`, `RX_CDR_*`, and `RX_DPLL_*`: link BERT controls/errors, CDR configuration/status, and DPLL frequency/bounds.
- `C20_PHY_CR1_LANE3_DIG_RX_ADPTCTL_*`: extensive RX adaptation controls, thresholds, reset bits, ATT/VGA/CTLE/DFE status fields, DFE VDAC offsets, slicer levels, DCC IDAC offsets, fast flags, SSM configuration, and SSM final-code status.
- `C20_PHY_CR1_LANE3_DIG_RX_STAT_*`: statistic/match/counter controls, sample counters, load values, statistic stop and shadow counter fields.
- `C20_PHY_CR1_LANE3_DIG_RX_IQC_CTL_*`: IQ calibration reset adjustment, configuration, and FSM status fields.
- `C20_PHY_CR1_LANE3_DIG_ANA_XF_RX_*`: analog crossbar RX override/output/input fields for RX control, power, signal detect, VCO override, calibration, DAC/VDAC/rtrim, AFE override, scope, slicer control, IQC bypass/data adjustment, loopback, AFE update, sample selects, termination code, analog status, and analog control registers `ANA_CREG00` through `ANA_CREG11`.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_PCS_XF_*`: TX PCS lane override/input/output handshakes and context configuration.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_FW_XF_*`: TX firmware crossbar reset/request/power-state/rate/width/equalization override fields and simple input/output handshake fields.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_IRQ_CTL_*`: TX interrupt mask, enable flags, individual IRQ status bits, and corresponding clear registers for rate, reset, request, loopback, rtune, term control, and transceiver mode events.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_CTL_*`: TX FSM, clock, off-candidate status, rate IRQ ack, term code, firmware power-up done, and MPLL resistor calibration controls.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_PMA_XF_*`: TX PMA lane/supervisor override, rtune, and PMA input/output fields.
- `C20_PHY_CR1_RAWLANE0_DIG_RX_PCS_XF_*`: RX PCS override/input/output handshakes and RX context configuration for equalization, CDR/VCO, rate, width, signal-detect thresholds, adaptation, and unique ID.
- `C20_PHY_CR1_RAWLANE0_DIG_RX_FW_XF_*`: RX firmware crossbar reset/request/rate/width/DFE/adaptation override fields, RX valid override, adaptation ack/FOM, TX preset/main/post direction hints, RX clock control, and ACK output.
- Beginning of `C20_PHY_CR1_RAWLANE0_DIG_RX_IRQ_CTL_IRQ_MASK`: visible shifts for RX request, rate, pstate, adapt request/disable, reset, term-control, global margin, and IQ-start margin interrupt mask fields.

## Control Flow

There is no runtime control flow in this chunk. These macros become compile-time constants that are consumed by register access helpers, register table macros, and read-modify-write code elsewhere in the AMD display and GPU driver.

The typical consumer flow is:

1. DCN 3.2.0 code includes `dcn_3_2_0_offset.h` for register offsets and this `dcn_3_2_0_sh_mask.h` file for fields.
2. Register helper macros token-paste a symbolic register and field name into the generated `__SHIFT` and `_MASK` names.
3. The helper clears the field with the mask, shifts the caller's value by the shift constant, and writes the result through MMIO or a register table.
4. Status and IRQ consumers read a register, mask the field, shift it down, and use the decoded value to drive firmware/PHY/link-training logic.

The control-flow impact is therefore indirect but hardware-critical: bad field definitions can make otherwise correct driver logic program or decode the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumer writes can affect RX lane power sequencing, analog/DIG clock enables, CDR/VCO/DPLL calibration, adaptation state machines, SSM scans, IQ calibration, signal-detect thresholds, loopback, TX/RX PCS/FW/PMA handshakes, IRQ masking, and interrupt clear/status behavior.
- Consumer reads can observe RX power-state FSM state, VCO calibration done/correct/up status, adaptation done/state/code values, DFE tap codes, statistic counters, sample done bits, analog status outputs, PCS/FW ACKs, RX valid override state, adaptation figure of merit, and TX/RX interrupt status bits.
- Most registers in this slice are 16-bit field layouts. The generated masks commonly cover every bit either as named fields or reserved fields, which supports full-register preservation in read-modify-write sequences.
- Override registers commonly pair a value bit or value field with an `*_OVRD_EN` bit. Consumers must set both correctly when forcing PHY state and must avoid leaving override enables asserted accidentally.

## Dependencies

- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`; this chunk only supplies bit positions and masks, not MMIO addresses.
- Known in-tree includers of this DCN 3.2.0 shift/mask header include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, and DCN 3.2 GPIO factory/translation code.
- DCN 3.2.0 offset consumers also include `dcn32_clk_mgr.c` and `dcn32_resource.c`, so field definitions from this header may be used by clock/resource setup paths through shared register macros even when not directly obvious from this chunk.
- Register access depends on AMD display and amdgpu MMIO helpers plus generated register-list macros that expect exact macro spellings and suffix conventions.
- The closely related generated DPCS header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` contains matching-looking C20 PHY CR1 field families; that is useful as a comparison source but does not replace this DCN 3.2.0 contract.

## Risks And Invariants

- Exact generated values are the primary invariant. A single wrong shift or mask can redirect a field update to adjacent control or reserved bits.
- `__SHIFT` and `_MASK` definitions must remain paired by register and field name. Many consumers build field accesses by token-pasting, so spelling, suffixes, and double-underscore structure are ABI-like within the driver source.
- Reserved field masks are not disposable. Removing or renaming them can break generated-field users or weaken full-register validation.
- Override-enable fields are risky because setting an override value without its enable bit has no effect, while setting an enable bit with a stale value can force PHY behavior unexpectedly.
- IRQ status and IRQ clear registers use very similar names. Mixing `*_IRQ` with `*_IRQ_CLR` or mask/enable fields can compile but invert interrupt behavior.
- Adaptation, calibration, CDR, DPLL, and VCO fields describe coupled hardware state machines. These definitions should not be edited by hand unless synchronized with the ASIC register database.
- The chunk crosses from lane-specific `LANE3` RX/analog definitions into `RAWLANE0` TX/RX crossbar definitions. Copying fields across those prefix domains would compile only if the macro name exists, but would target the wrong logical lane/register family in generated register tables.
- This range is not a standalone complete header slice. It starts after the beginning of one register definition and ends before another register's complete definition.

## Unresolved Cross-Chunk References

- Lines before 102766 contain the `C20_PHY_CR1_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P1` comment and its shift definitions plus earlier P1 masks. This chunk only sees the final P1 masks.
- Lines after 105169 contain the remaining `C20_PHY_CR1_RAWLANE0_DIG_RX_IRQ_CTL_IRQ_MASK` shifts and all masks for that register, including margin VDAC/error-clear/init/finish fields and reserved bits.
- The rest of the header contains additional raw-lane RX IRQ definitions and later generated DCN 3.2.0 field groups, plus the include-guard close.
- The matching register offsets and base index data are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The hardware programming sequences that interpret these fields are outside the chunk, especially DCN 3.2 PHY/link, DMUB, IRQ service, clock/resource, GPIO, and amdgpu GMC paths.
- The ASIC register generator/source database is not present in this slice; field semantics are inferred from generated names and surrounding register grouping rather than authoritative hardware documentation.
