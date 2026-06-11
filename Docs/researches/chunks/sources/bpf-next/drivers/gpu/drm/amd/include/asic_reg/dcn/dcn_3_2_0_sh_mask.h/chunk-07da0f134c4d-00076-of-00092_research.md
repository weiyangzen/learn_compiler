## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field header. It defines C preprocessor constants for bit shifts and masks for many `C20_PHY_CR3_LANEX_DIG_*` PHY lane registers. The visible portion is entirely macro definitions, with no functions, structs, includes, or executable logic.

Important symbol families include TX override and ASIC input/output fields, TX power control, TX DCC, TX statistics, TX clock alignment, TX LBERT test pattern controls, analog TX override/status/control registers, RX override and ASIC input/output fields, RX power control, RX VCO calibration, RX CDR/DPLL controls, RX adaptation controls, RX statistics, RX IQC, and analog RX override/calibration fields. Each field generally appears as paired macros:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the bit mask, usually within a 16-bit register.

The constants encode hardware ABI: driver code elsewhere can compose, read, and update packed register fields without hard-coded numeric literals. Dependencies are implicit rather than textual in this chunk: consumers must use these names together with matching register address definitions and MMIO/register access helpers from the AMDGPU/DCN stack. The file itself has no direct dependency declarations in the visible slice.

Integration role is low-level hardware register description. Higher-level display/PHY bring-up code would use these masks for lane configuration, power-state transitions, transmitter equalization, receiver adaptation, VCO/CDR tuning, loopback/BERT testing, and status polling. Because these are register contract definitions, correctness depends on exact alignment with the ASIC register specification.

Risks are mostly data-definition risks. A wrong shift or mask can silently program the wrong bitfield, corrupt adjacent reserved bits, or misread status. Reserved masks are explicitly present and should be treated carefully by writers. The chunk begins mid-definition (`TX_OVRD_IN_2__DISABLE_MASK`) and ends mid-definition (`RX_CAL_1__RX_ANA_CAL_LPFBYP_EN_OVRD_`), so this is not a complete file view. One visible naming oddity appears in `C20_PHY_CR3_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P2`, where the bleeder field is named `RX_P0_ANA_BLEEDER_EN` inside a `P2` register; that may be generated source truth or a typo, but cannot be resolved from this chunk alone.

Study notes: read these macros by register block prefix first, then by field suffix. The repeated P-state blocks show near-identical TX/RX enable sequencing fields across `P0`, `P0S`, `P1`, and `P2`. Override registers frequently pair a value bitfield with an `OVRD_EN` bit, while status registers expose FSM states, done bits, counters, and calibration results. Values with masks like `0xFFFFL`, `0x7FFFL`, and `0x8000L` indicate full or high-bit status/control packing in 16-bit register slices.
