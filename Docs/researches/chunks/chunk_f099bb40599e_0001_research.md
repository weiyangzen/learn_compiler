# Chunk Research: chunk_f099bb40599e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 1-2434

## Scope

This chunk is the opening portion of a generated AMDGPU DPCS 3.1.4 register shift/mask header. It contains the SPDX/MIT license, an include guard named `_dpcs_3_1_4_SH_MASK_HEADER`, the `dpcssys_cr0_rdpcstxcrind` address-block marker, and preprocessor constants for DPCS CR0 supervisory and lane register fields.

The chunk exposes 2,159 `#define` lines in this range: one header-guard define plus 1,083 `__SHIFT` constants and 1,075 `_MASK` constants across about 246 commented register groups. The shift/mask imbalance is expected at this boundary because the line range ends inside the `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` register definition.

## APIs And Exports

The public API is entirely preprocessor-level. Consumers include this header to get symbolic field positions and bit masks for packed MMIO register access. Naming follows:

- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>__SHIFT` for the zero-based bit offset.
- `DPCSSYS_CR0_<BLOCK>_<REGISTER>__<FIELD>_MASK` for the already-positioned bit mask, usually 16-bit wide and suffixed with `L`.
- Comment-only register labels, such as `//DPCSSYS_CR0_SUP_DIG_REFCLK_OVRD_IN`, delimit the following field constants but do not themselves define addresses.

The first large API group is `DPCSSYS_CR0_SUP_*` from lines 32-983. It covers shared supervisory digital and analog-facing fields: reference clock overrides, MPLLA/MPLLB divider and HDMI clock controls, PLL override inputs, spread-spectrum clocking peak and step-size fields, charge-pump fields, ASIC input mirrors, power-control state and timers, bandgap/reference power-up timing, RTUNE configuration/status, analog override outputs, and PMIX controls.

The second group starts lane-specific exports. `DPCSSYS_CR0_LANE0_*` spans lines 984-1770 and defines lane 0 ASIC override, ASIC input/output mirror, TX power-control, clock alignment, LBERT, RX statistics, and analog TX override/status fields. `DPCSSYS_CR0_LANE1_*` starts at line 1771 and continues through the chunk boundary, defining the matching lane 1 ASIC override, TX power-control, OCLA, and the beginning of RX power-control fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

- Lines 24-25 open `_dpcs_3_1_4_SH_MASK_HEADER`.
- The closing `#endif` is not visible in this chunk and must appear in a later chunk.

Operationally, control flow is delegated to including C sources or helper macros elsewhere in AMDGPU. Those users combine a register address from a paired offset/header file with these shift and mask constants to read, update, or test individual fields.

## State Model

The represented hardware state is grouped around DPCS CR0:

- Shared SUP/DIG state includes reference clock selection/enables, `REF_USE_PAD`, bandgap enable, HDMI mode, MPLLA/MPLLB dividers, PLL enable/standby/frequency/calibration, fractional-N parameters, SSC parameters, charge-pump values, prescaler and RTUNE state, MPLL power finite-state-machine status, analog override outputs, and PMIX selection.
- Lane 0 state includes TX and RX override handshakes, pstate/rate/width controls, reset/data-enable/clock-ready flags, CDR and adaptation controls, TX main/pre/post cursor fields, DCC DAC controls, TX pstate power sequencing, RX statistic counters/match controls, LBERT test pattern controls, and analog TX equalization/termination/status fields.
- Lane 1 state mirrors the lane 0 layout for most TX and ASIC controls and adds visible RX override/equalizer/CDR fields before entering RX power-control at the chunk end.

The constants are declarative. They do not store mutable software state, but incorrect values directly affect MMIO bit packing and therefore hardware state transitions in code that includes this file.

## Dependencies

This chunk has no C includes and no type/function dependencies. Its practical dependencies are external:

- A paired register-offset header, likely in the same generated ASIC register directory, supplies register addresses corresponding to the comment labels.
- AMDGPU register access helpers, commonly macro families such as field prepare/get/set helpers, consume the `__SHIFT` and `_MASK` names.
- The definitions depend on the DPCS 3.1.4 hardware specification and generated naming consistency across lanes and related headers.

The header intentionally uses only preprocessor constants, so it can be included from low-level kernel C without object-code impact.

## Risks And Edge Cases

- The file is generated and very large. Manual edits risk subtle hardware regressions because a one-bit shift or mask error can misprogram clocks, PLLs, resets, lane power, equalization, or calibration.
- This chunk contains many A/B and lane 0/lane 1 repeated patterns. Copy-generation drift is a risk: consumers may assume equivalent fields across MPLLA/MPLLB or lane 0/lane 1, but visible differences exist, especially in RX-related lane 1 definitions and pstate/timing coverage.
- Several fields are named `RESERVED`, `RESERVED_15_*`, or `NC7_0`. They are still exported as masks/shifts, but driver code should avoid writing non-reset values unless the hardware spec requires it.
- The constants are mostly 16-bit masks with `L` suffixes. Callers must use appropriate integer widths and avoid unshifted values that exceed the mask width.
- The line range ends mid-definition for `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0`: only the shifts and the first four masks are present here. Any research or validation limited to this chunk must not conclude the register is fully described.

## Unresolved Cross-Chunk References

- The closing include guard is outside this chunk.
- The rest of `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` is outside this chunk, including masks for fields after `RX_P0_ANA_CLK_EN`.
- Later lane 1 RX power-control registers and likely additional lane/register families are outside this chunk. They are needed to compare full lane 0/lane 1 symmetry and to identify whether lane 0 RX power-control appears earlier, later, or under a different generated ordering.
- Register address definitions for the commented register names are not in this file range and must be correlated with the paired offset header to connect these field APIs to actual MMIO addresses.
