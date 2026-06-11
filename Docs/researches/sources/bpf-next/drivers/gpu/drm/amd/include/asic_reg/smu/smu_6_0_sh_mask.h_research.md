# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_sh_mask.h

Source group: `group-001540-1243e0089803`
Grouped report: `Docs/researches/groups/group-001540-1243e0089803_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_6_0_sh_mask.h`
Purpose: companion bitfield-definition header for SMU 6.0 registers. It defines `*_MASK` and `*__SHIFT` macros for packing/unpacking register fields, again as a hardware ABI description rather than logic.

Important symbols/configuration: it covers the same major blocks as the `*_d.h` file: PLL/clock (`CG_SPLL_*`, `SPLL_CNTL_MODE`, `MPLL_BYPASSCLK_SEL`), power management (`GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `TARGET_AND_CURRENT_PROFILE_INDEX`), thermal/fan/tach (`CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `CG_FDO_CTRL*`, `CG_TACH_*`), GPIO (`GPIOPAD_*` with dense per-bit interrupt/pinstrap definitions), LCAC controls, SMC indirect/message registers, and THM temperature monitor payload fields (`TEMP`, `VALID`, `Z`) for many sensor slots.

Dependencies and integration role: consumers combine this file with `smu_6_0_d.h` register addresses and generic register access helpers/macros. The file is central to read-modify-write correctness because it codifies field widths and bit positions that firmware/driver code must preserve.

Risks: bulk-generated repetition makes copy/paste or generation defects hard to spot manually. Several names suggest versioning inconsistencies or aliasing hazards, for example both `TARGET_AND_CURRENT_PROFILE_INDEX` and `TARGET_AND_CURRENT_PROFILE_INDEX_1` families appear, and a few masks omit the `L` suffix or vary stylistically; consumers must not assume uniform formatting. Since nearly all fields are raw integer masks, signedness/width bugs are possible if callers use narrow types.

Study notes: for reverse engineering, the thermal monitor blocks are especially systematic: each `THM_TMON[0|1]_*_DATA` register uses the same `TEMP`/`VALID`/`Z` layout. The GPIO section is also highly regular, which helps when mapping single-bit events across enable/polarity/type/status/ack registers.
