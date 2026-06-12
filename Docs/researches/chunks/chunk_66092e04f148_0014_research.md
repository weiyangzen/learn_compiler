# Chunk Research: chunk_66092e04f148_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 32539-35066

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains C preprocessor constants for register bitfields, not executable driver code. The range begins in the trailing mask definitions for `GFX_ICG_GL2A_CTRL` clients 5-15, then covers GC power/clock gating, hypdec remap/status/control registers, PSP-visible command processor/debug/CAM registers, GFX IMU mailbox/interrupt/control registers, GC CAC accumulator registers, LUT programming fields, fixed-pattern counters, and the start of `HW_LUT_UPDATE_STATUS`.

The chunk has 2,152 visible `#define` lines across 361 register-name blocks. Most blocks define paired `__SHIFT` and `_MASK` macros for a field, with naming shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. It has no structs, enums, functions, inline helpers, or include-guard boundaries.

## APIs And Data Defined

- The exported API surface is generated macro data consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and raw mask operations. These macros define bit positions and masks; the matching register offsets are in `gc_11_5_0_offset.h`.
- The opening lines complete the previous `GFX_ICG_GL2A_CTRL` register block with `CLIENT5_OVERRIDE_MASK` through `CLIENT15_OVERRIDE_MASK`. The corresponding shifts and earlier masks are outside this chunk.
- `CGTT_*_CLK_CTRL` blocks define clock-gating and soft-stall overrides for CP/CPF/CPC/RLC/SC/PH-style units. Common fields include `OFF_HYSTERESIS`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE_*`, and many per-subunit SC/PBB stall and clock override bits.
- `GFX_ICG_*`, `GCEA_ICG_CTRL`, `GL1*`, `CHI_CHR_MGCG_OVERRIDE`, `ICG_*`, and `GFX_ICG_UTCL1_CTRL` blocks expose idle clock-gating override masks for graphics cache, crossbar, shader/cache, LDS, GL2, TCP, RMI, GCR, CHC, and related clients.
- The `gc_hypdec` address block starts at line 33290. It includes selectors/data registers such as `GFX_PIPE_PRIORITY`, `GRBM_GFX_INDEX_SR_SELECT/DATA`, `GRBM_GFX_CNTL_SR_SELECT/DATA`, remap controls for SE/SA/WGP/RB, SDMA status/busy bits, RLC semaphore/status/clock/pace/interrupt fields, RLC microcode/IRAM/DRAM/scratch address-data windows, pipe steering registers, and user-visible shader/RB/TCC configuration masks.
- The `gc_pspdec` address block defines CP/MES/MEC/GFX RS64 debug memory index/data pairs, PSP debug fields, GRBM security/CAM index/data fields, and high/upper CAM data fields.
- The `gc_gfx_imu_gfx_imudec` address block defines IMU-host communication and control fields. It includes `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47` full-width data masks, mailbox access-control fields, RLC/SoC command and status fields, scratch registers, timestamp/GTS offset fields, PIC interrupt mask/level/edge/status blocks, interrupt priorities, IH control/status, clock/doorbell/RLC throttle/DPM/fence/core/reset/power-good controls, RAM address/data windows, and GFX IH gasket control.
- The `gc_gfx_imu_gfx_imu_pspdec` address block contributes IMU instruction RAM address/data fields.
- The `gccacind` address block defines GC CAC identification/control and many full-width `ACCUMULATOR_31_0` fields for CP, EA, UTCL2 router/VML2/walker/ATCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, and RLC accumulator registers.
- LUT blocks define compact packed pattern fields for transitions such as `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, and `PWRBRK_RELEASE_TO_STALL_LUT_*`. Release-to-stall and power-break release-to-stall fields use 3-bit pattern masks packed every 4 bits; stall-to-release fields use 5-bit masks packed every 8 bits.
- `FIXED_PATTERN_PERF_COUNTER_1` through `FIXED_PATTERN_PERF_COUNTER_10` define 17-bit `PERF_COUNTER` fields.
- The final visible block starts `HW_LUT_UPDATE_STATUS` and includes shifts through `UPDATE_TABLE_2_ERROR__SHIFT`; the rest of this status register is outside the requested line range.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants that later driver code uses to construct bitfield values or decode register contents.

The typical consuming flow is:

1. GC 11.5.0 code includes `gc_11_5_0_offset.h` and `gc_11_5_0_sh_mask.h`.
2. A driver path reads or builds a 32-bit register value using a `reg...` offset macro from the offset header.
3. `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, or direct mask logic token-pastes the register and field names from this header.
4. The generated shift/mask selects the intended hardware field before MMIO read/write helpers touch device state.

Because this header is data-only, behavior changes only indirectly. A wrong field value here can make otherwise valid driver control flow program the wrong bits for clock gating, IMU mailbox/debug setup, interrupt routing, RLC/pipe steering, remap configuration, CAC accounting, or LUT update status handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no memory or MMIO access.
- Consumer-visible state includes GC power and clock gating overrides, graphics cache/client gating, SDMA/RLC status surfaces, GRBM remap and CAM data windows, GFX IMU mailbox and control state, PIC/IH interrupt state, IMU RAM access windows, CAC accumulator values, packed transition LUT patterns, fixed-pattern counters, and hardware LUT update status bits.
- Many status/data registers are full-width fields with `0xFFFFFFFFL` masks. These indicate that consumers should treat the whole 32-bit register as the field value, not as a narrow bit flag.
- Several control blocks use paired low-bit flags and wider packed subfields. For example, `GFX_IMU_PIC_INT_*` blocks expose one bit per interrupt source, while LUT and access-control blocks pack small multi-bit fields at regular offsets.
- The chunk crosses generated address-block boundaries: it starts under the prior `gc_pwrdec` block, then enters `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes this exact shift/mask header with `gc_11_5_0_offset.h`; its GCVM paths show the canonical `REG_SET_FIELD` and `REG_GET_FIELD` consumption pattern for generated GC masks.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; this chunk supplies only fields, not register addresses.
- Register helper macros and MMIO helpers come from the AMDGPU/SOC15 stack, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and `WREG32_FIELD15_PREREG`.
- IMU logic in files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c` uses the same `regGFX_IMU_*` register family and firmware names for GC 11.5.x devices, although that file includes the GC 11.0.0 generated headers in this tree.
- Family selection for GC 11.5.0 is visible in discovery/display code via `AMDGPU_FAMILY_GC_11_5_0`; those paths determine when this ASIC register contract is relevant.
- Neighbor generated GC headers for other ASIC versions contain similar field families. They are useful for comparison but are not interchangeable because masks and shifts are part of the hardware ABI for a specific IP version.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any mask or shift edit can silently corrupt MMIO bitfield programming while still compiling.
- `__SHIFT` and `_MASK` pairs must remain synchronized. Consumers usually rely on both through token-pasting macros; a missing or renamed half breaks compilation, while a numerically inconsistent pair can corrupt hardware state.
- Cross-chunk boundaries are incomplete. The first visible lines are only the tail masks for `GFX_ICG_GL2A_CTRL`, and the last visible lines are only the first shifts for `HW_LUT_UPDATE_STATUS`.
- Full-width masks such as `0xFFFFFFFFL` are intentional for data, accumulator, RAM, mailbox, scratch, and status registers. Automated lint should not treat them as suspicious overflow or overly broad masks.
- Many fields are packed with deliberate gaps. LUT fields, interrupt-priority fields, access-control fields, and update-status error-step fields do not necessarily cover every bit.
- Repeated register families are easy to miscompare: `GFX_IMU_C2PMSG_*`, `GFX_IMU_SCRATCH_*`, `GC_CAC_ACC_*`, `FIXED_PATTERN_PERF_COUNTER_*`, and LUT ranges are regular but not semantically identical.
- Clock-gating override fields can affect power/performance and hang-debug behavior. A copied field from a nearby block may compile but target a different graphics subunit.
- Generated comments such as `addressBlock:` are the only local grouping metadata in this header slice; losing them would make later audit and merge work harder even though C compilation may still succeed.

## Unresolved Cross-Chunk References

- Lines before 32539 contain the beginning of `GFX_ICG_GL2A_CTRL`, including its comment, shifts, and masks through `CLIENT4_OVERRIDE_MASK`.
- Lines after 35066 contain the rest of `HW_LUT_UPDATE_STATUS`, including additional update-table shifts and all visible masks for the status register.
- The exact register addresses and base indices are outside this file slice and must be resolved through `gc_11_5_0_offset.h` and SOC15 base-address machinery.
- The runtime semantics of several hardware mechanisms are only inferable from names here. For example, the precise meanings of IMU mailbox access levels, RLC pace fields, CAC accumulator units, and LUT pattern encodings require consuming code or AMD register documentation outside this chunk.
- This chunk does not show the include guard start/end or any generator metadata beyond register and address-block comments, so standalone-header validity cannot be established from this range alone.
