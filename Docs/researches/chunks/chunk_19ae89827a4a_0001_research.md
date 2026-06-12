# Chunk Research: chunk_19ae89827a4a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 1-4470

## Scope

This chunk is the opening slice of the generated AMD GMC 6.0 register field mask header. It contains the license comment, the start of the include guard `GMC_6_0_SH_MASK_H`, and 4,446 visible `#define` entries. There are no C functions, structs, enums, inline helpers, executable statements, or local variables.

The macros follow the AMD register-header convention: `REGISTER__FIELD_MASK` gives a packed bit mask and `REGISTER__FIELD__SHIFT` gives the low bit position. Most values are 32-bit hexadecimal constants with an `L` suffix. Consumers combine these field constants with matching register address/index constants from `gmc_6_0_d.h` and common AMDGPU register helpers.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for these GMC 6.0 hardware areas:

- Address Translation Cache and ATS fields, including `ATC_ATS_CNTL`, ATS debug/default page/fault status/control registers, L1 read/write TLB controls and status, L2 translation request controls, ATC clock-gating fields, aperture ranges, and per-VMID PASID mapping/update-status fields.
- GMCON control fields for GMC debug/stall/clear state, stutter and self-refresh control, deep sleep and critical-register lock bits, performance monitor setup/results, PGFSM read/write/config access, RENG RAM/index/execute controls, and register-save include/exclude ranges.
- Memory controller arbiter fields under `MC_ARB_*`, covering address hashing, read/write age groups, bank mapping, burst timing, CAC weights, DRAM timing, FED and GECC controls/status/debug, lazy timers, list-manager limits, min clocks, refresh, replay, return credits, RTT training/debug windows, SQM, page/open policies, watermark mode, and group weights.
- Built-in self-test fields under `MC_BIST_*`, including auto command setup, command/control status, comparator controls, data masks/words, direction controls, start/end/mismatch addresses, read data, EDC, and status counters.
- Clock-gating and CITF fields under `MC_CG_*` and `MC_CITF_*`, including MCD/channel write enables, dataport payloads, interface credits, DAGB delay/control, internal credits, per-path clock-gating delay fields, performance monitor result bits, remaining request credits, return ordering/priority modes, watermark decrement controls, and extra client enable bits.
- MC configuration and hub-interface fields under `MC_CONFIG*` and `MC_HUB_*`, including hub clock-gating/status/idle/power metadata, read-request and write-data-path controls, credits, per-client burst/lazy/stall/blackout fields, status/availability bits, write-return controls, and MGPU/XDMA/XDP client fields.
- IO impedance and memory PHY calibration/debug fields under `MC_IMP_*`, `MC_IO_APHY_STR_CNTL_*`, `MC_IO_CDRCNTL*`, and many `MC_IO_DEBUG_*` lane/debug selector families. The visible IO-debug macros repeatedly define four 8-bit `VALUE0..VALUE3` fields for command/address/clock/DBI/DQ/DQB debug registers across D0/D1 variants.

Repeated register layouts are part of the public macro surface. Examples include `ATC_VMID0_PASID_MAPPING` through `ATC_VMID15_PASID_MAPPING`, `MC_ARB_AGE_RD/WR` group 0-7 fields, repeated hub client blocks for HDP/MCIF/RLC/SEM/SMU/UMC/UVD/VCE/VMC/XDMA paths, and the repeated `MC_IO_DEBUG_*_{D0,D1}` value-field shape.

## Control Flow

There is no runtime control flow in this chunk. The only conditional structure is the C preprocessor include guard opened at lines 23-24.

Typical consuming flow is external:

1. A GMC 6.0 implementation includes `gmc_6_0_d.h` for register addresses or indirect indexes and `gmc_6_0_sh_mask.h` for field masks/shifts.
2. Driver code uses token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or direct mask/shift expressions, to compose or decode 32-bit register values.
3. The resulting values are written to or read from GPU MMIO/indirect registers by AMDGPU, display, or power-management code.

The visible constants influence hardware programming indirectly. For example, ATS control fields can enable or disable address translation/PASID/PRI behavior; MC arbiter fields can adjust timings, credits, refresh and fairness behavior; hub fields can tune per-client read/write paths; and IO debug/calibration fields can expose or program memory PHY lane state.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its macros describe mutable hardware state in the GPU:

- ATC/ATS state: enablement, invalidation, translation request behavior, page fault logging/status, PASID to VMID mapping, aperture ranges, and L1/L2 TLB debug/status.
- GMCON state: GMC stall/clear/debug signals, stutter/self-refresh/deep-sleep policy, PGFSM control, register-save ranges, performance monitor setup, and RENG microcode/RAM controls.
- MC arbiter state: DRAM timing, read/write age rates, GECC modes and error status, replay/return-credit behavior, refresh, power management, watermarks, RTT training windows, and bank/page/rank grouping.
- MC BIST state: memory test command sequencing, address/data generation, loop counts, comparator/mismatch capture, and readback data.
- CITF/hub state: client credits, outstanding request/write status, blackout exemptions, lazy timers, max burst sizes, stall modes, watermark decrements, and availability bits for display, UVD/VCE, SMU, RLC, HDP, MCIF, VM, XDMA, and related clients.
- MC IO/PHY state: impedance calibration, APHY strength settings, CDR controls, and debug register lane values for address/command/clock/DBI/DQ/DQB groups.

Because these are preprocessor constants, local failure modes are compile-time or hardware-programming issues in consumers. A wrong mask/shift can silently set the wrong hardware bit, preserve a stale field, clear an unrelated field, or make token-pasting helpers fail to compile.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_d.h`. This chunk supplies field layouts only; it does not define the `mm...` or `ix...` addresses needed to access the registers.
- Direct includes found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.c`, `si.c`, `dce_v6_0.c`, `gfx_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c`.
- Consumers depend on common AMDGPU register access helpers and token-pasting field helpers that expect exact macro spelling in the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` forms.
- Similar generated GMC field headers exist for later hardware generations (`gmc_7_0_sh_mask.h`, `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, `gmc_8_2_sh_mask.h`), but GMC 6.0 values must be treated as generation-specific hardware contract data.

## Risks And Invariants

- Numeric fidelity is the central invariant. These constants are hardware ABI data; any manual edit can break memory-controller programming without obvious compile-time errors.
- Macro names are also API. Renaming, reordering generated families, or changing suffix spelling can break token-pasting users even when the numeric value is unchanged.
- Mask/shift pairs must remain paired. Missing either side can break helpers that require both definitions.
- Many repeated blocks have identical layouts across instances. Copy/paste or generator drift across VMID, hub-client, MCD, D0/D1, or DQB lane families could compile while programming the wrong instance or lane.
- Several fields use full 32-bit masks such as page addresses, RAM data, BIST data words, and debug dataports. Consumers must not assume every field is narrow or safely composable with unrelated bits.
- Hardware status/clear fields are mixed with control fields in the same generated header. Consumers need register-specific semantics from hardware documentation or surrounding driver code before writing masks that look like simple booleans.
- The source is generated-style register data. The safe maintenance path is regeneration from the authoritative ASIC register database, not local hand edits.

## Unresolved Cross-Chunk References

- Lines after this chunk complete `MC_IO_DEBUG_DQB2L_OFSCAL_D0`: this range ends at `MC_IO_DEBUG_DQB2L_OFSCAL_D0__VALUE2_MASK`, while the corresponding `VALUE2__SHIFT` and `VALUE3` mask/shift entries begin immediately after line 4470.
- The include guard is opened in this chunk, but the closing `#endif` is outside the requested range.
- Remaining `MC_IO_DEBUG_*` lane/debug families and later GMC register families are outside this chunk, so the full IO debug pattern cannot be validated from this slice alone.
- Absolute register addresses and indirect-index constants are unresolved here and must be taken from `gmc_6_0_d.h`.
- Actual programming paths, sequencing requirements, reset values, read/write side effects, and ASIC-specific workarounds are outside this macro-only chunk in the AMDGPU, display, and power-management source files that include the header.
