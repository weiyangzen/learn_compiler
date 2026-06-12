# Chunk Research: chunk_d2d3082a15a2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 17096-19508

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values, plus generated register-name comments. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts at the tail of `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`, immediately after that register's `__SHIFT` definitions from the previous chunk. It then covers a large portion of the CR1 DPCS system and lane register map: supervisor digital/analog PLL, RTUNE, bandgap, lane0 transmit/stat/analog fields, and lane1 transmit/receive override and power-control fields. It ends inside `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, before that register's remaining shifts and all masks.

Visible block transitions are:

- CR1 supervisor PLL clock override tail: `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN` masks only.
- CR1 supervisor MPLL override fields for `MPLLA` and `MPLLB`: enable, divider, VCO, fractional-N, SSC, charge-pump, and gain-scheduled charge-pump controls.
- CR1 supervisor ASIC input and override-output mirror fields for MPLL A/B, div clocks, HDMI clocks, level, bandgap, RTUNE, prescaler, and PMIX state.
- CR1 supervisor analog control and status fields: prescaler, RTUNE, bandgap, switch power measurement, MPLL power-control status/timers/calibration/DAC, SSC generator spread type, clock/reset power-up timing, and RTUNE calibration/configuration/status.
- CR1 lane0 digital ASIC override and ASIC mirror fields, lane0 TX power-state and power-up timing fields, DCC DAC access fields, TX clock-align and LBERT fields, RX statistic/match/counter fields, and lane0 analog TX override/status fields.
- CR1 lane1 digital ASIC override and ASIC mirror fields, including RX override/equalizer/CDR/VCO inputs, OCLA, TX power-state and power-up timing fields, DCC DAC access fields, TX clock-align and LBERT fields, and the start of lane1 RX power-control state fields.

## APIs And Data Defined

- The public API surface in this chunk is 2,170 generated `#define` macros under 243 visible register comment headers.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for bit masks.
- Numeric values are compile-time constants. In this DPCS slice they are mostly 16-bit register field layouts, with masks such as `0x0001L`, `0x001CL`, `0x7F00L`, `0xF800L`, and `0xFFFFL`.
- Macro names are the meaningful exported interface. Consumers can use them directly or through token-pasting register-helper macros that combine register names with field names.

Major visible register families:

- `DPCSSYS_CR1_SUP_DIG_MPLLA_*` and `DPCSSYS_CR1_SUP_DIG_MPLLB_*`: MPLL override controls, multipliers, SSC peak/step-size, fractional-N quotient/remainder/denominator, charge-pump controls, ASIC input mirrors, power-control override/status/timer/calibration fields, analog DAC outputs, and SSC generator spread type.
- `DPCSSYS_CR1_SUP_DIG_SUP_*`, `PRESCALER_*`, `LVL_*`, `BANDGAP_*`, and `RTUNE_*`: supervisor-level override controls, output mirrors, analog tuning requests, bandgap/prescaler/level inputs, RTUNE set values/status/config counters, and TX calibration code.
- `DPCSSYS_CR1_SUP_ANA_*`: direct supervisor analog control fields for prescaler, RTUNE, bandgap, and switch power measurement.
- `DPCSSYS_CR1_LANE0_DIG_ASIC_*`: lane0 digital override inputs/outputs and ASIC mirror fields for TX and RX-facing lane signals.
- `DPCSSYS_CR1_LANE0_DIG_TX_PWRCTL_*`: lane0 TX P-state templates for P0, P0S, P1, and P2, TX power-up timing, DCC CR-bank/DAC access controls, clock alignment, and LBERT controls.
- `DPCSSYS_CR1_LANE0_DIG_RX_STAT_*`: lane0 RX statistic data masks, match controls, statistic controls, sample counts, statistic counters, calibration clock control, and stop control.
- `DPCSSYS_CR1_LANE0_DIG_ANA_*` and `DPCSSYS_CR1_LANE0_ANA_*`: lane0 analog TX override outputs, termination/equalization/DCC/status fields, direct analog override measurement/power/alt-bus/ATB/DCC/term/misc fields.
- `DPCSSYS_CR1_LANE1_DIG_ASIC_*`: lane1 lane/TX/RX override inputs, RX equalizer override inputs, override outputs, ASIC mirror inputs/outputs, RX CDR/VCO inputs, and OCLA.
- `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_*`: lane1 TX P-state templates for P0, P0S, P1, and P2, TX power-up timing, DCC CR-bank/DAC access controls, clock alignment, and LBERT controls.
- `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_*`: lane1 RX power-state templates for P0, P0S, P1, and the beginning of P2.

## Control Flow

There is no direct runtime control flow in this chunk. The preprocessor only publishes symbolic bit layouts.

The typical consuming flow is:

1. A DCN 3.1.4 implementation source includes this header together with the matching DPCS offset header.
2. Register definitions or register-helper macros refer to the exported field names, either directly or through token-pasted identifiers.
3. AMD display register helpers use each `__SHIFT` and `_MASK` pair to pack, update, read, or decode a field in a hardware register.
4. The resulting MMIO transactions program CR1 DPCS supervisor PLL/tuning state and per-lane PHY TX/RX override, calibration, power, diagnostic, and status behavior.

Because this file only supplies field layout data, a wrong constant does not create local control-flow symptoms. It instead changes how downstream driver paths manipulate hardware bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate hardware state in CR1 DPCS supervisor and lane registers.
- Visible supervisor state includes MPLL enable/divider/VCO/fractional-N/SSC settings, charge-pump parameters, PMIX state, prescaler/bandgap/RTUNE state, calibration status, clock/reset power-up timing, and analog override outputs.
- Visible lane0 state includes TX override inputs/outputs, TX equalization and termination override outputs, TX power-state templates, TX power-up timing, DCC DAC addressing/control/acknowledge fields, LBERT fields, and RX statistic/match/counter controls.
- Visible lane1 state includes TX/RX override inputs, RX equalizer/CDR/VCO ASIC inputs, TX power-state templates, TX power-up timing, DCC DAC controls, LBERT fields, and RX power-state templates.
- Many fields are paired enable/value controls, for example `*_OVRD_EN`, `*_OVR_EN`, `*_UPD`, request/acknowledge pairs, force/disable/status-style fields, and explicit reserved bit ranges. Those pairings are important state invariants for callers that update one field while preserving neighbors.

## Dependencies

- This header is protected by the file-level `_dpcs_3_1_4_SH_MASK_HEADER` include guard opened near the top of the file and closed after later chunks.
- The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`. This chunk supplies bit layouts; the offset header supplies register addresses such as `ixDPCSSYS_CR1_SUP_DIG_MPLLA_OVRD_IN_0` and lane1 TX power-control offsets.
- A visible in-tree include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h` alongside the DCN 3.1.4 offset/mask headers before including `reg_helper.h`.
- Field macros are normally consumed by AMD display register helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, and `REG_GET`, or by generated register-list macros in DCN resource and hardware programming code.
- Hardware semantics depend on the ASIC register database that generated this header. That source database is not present in this chunk.

## Risks And Invariants

- Generated-map fidelity is the core invariant. Manual edits to shifts, masks, field spelling, or register spelling can compile cleanly while redirecting MMIO updates to the wrong bit range.
- Shift/mask pairs must stay consistent. For example, a shift of `0x7` with a multi-bit mask starting at bit 7 must remain aligned; otherwise helper macros will silently pack values incorrectly.
- The chunk contains many repeated A/B and lane0/lane1 families. Copying a field between `MPLLA` and `MPLLB`, or between lane0 and lane1, can produce plausible names that target the wrong physical block.
- P-state definitions for TX and RX are dense and adjacent. Wrong masks in `TX_PSTATE_*` or `RX_PSTATE_*` fields can enable analog blocks in the wrong order, leave reset asserted, skip clock enables, or alter RX detection/VBOOST permissions.
- Calibration and tuning fields are hardware-sensitive: RTUNE, charge-pump, VCO calibration, DCC DAC, termination code, and equalization masks can affect link stability rather than failing at compile time.
- Reserved fields are explicitly represented. Consumers should preserve reserved bits unless the hardware sequence intentionally writes a documented full-register value.
- Debug/statistic fields such as LBERT, RX stat match/control/counters, OCLA, ATB, and DCC bank access can expose diagnostic behavior. Mispacked fields may make diagnostics unreliable or acknowledge the wrong request/status bit.
- This line range begins and ends mid-register. Local completeness checks must not assume the first and last visible register families are complete within this chunk.

## Unresolved Cross-Chunk References

- Lines before 17096 contain the start of the file, license/include guard, the CR0 DPCS map, earlier CR1 definitions, and the `__SHIFT` definitions for `DPCSSYS_CR1_SUP_DIG_MPLLB_HDMI_CLK_OVRD_IN`; this chunk only includes that register's masks.
- Lines after 19508 contain the rest of `DPCSSYS_CR1_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P2`, including remaining shifts and masks, plus later lane1 RX power-up timing/VCO calibration fields and subsequent DPCS register families through the final `#endif`.
- The matching offset macros are outside this chunk, so absolute MMIO addresses and base-instance mapping cannot be derived from this slice alone.
- The C call paths that use these field macros are outside the chunk. Field-level intent is inferred from generated names, comments, and include relationships, not from direct driver behavior in this slice.
- The authoritative generated-register source is not visible, so this report cannot validate whether repeated masks, reserved gaps, or field widths are hardware-intentional beyond local naming consistency.
