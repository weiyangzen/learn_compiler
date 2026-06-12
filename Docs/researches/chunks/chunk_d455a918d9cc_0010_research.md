# Chunk Research: chunk_d455a918d9cc_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 22802-25211

## Scope

This chunk is a middle slice of the generated AMD GC 12.0.0 shift/mask header. It contains C preprocessor bitfield constants only: `REGISTER__FIELD__SHIFT` values and `REGISTER__FIELD_MASK` values used by driver code to compose, extract, and update MMIO register fields.

The range is not a standalone header. It begins in the middle of `GFX_ICG_GL2C_CTRL`, after that register's field shifts were defined in the previous chunk, and ends in the middle of `TA_CNTL_AUX`, after its first fourteen shift macros and before the remaining shifts and all masks. Within the requested lines there are 2,177 visible `#define` directives: 1,088 shift macros and 1,089 mask macros. The one extra mask is expected because the chunk opens with trailing masks for a register whose shifts are outside the range.

Visible address blocks cover GC command/security and PSP-decoded registers, CH power/clock override registers, GFX IMU control and RAM access registers, GRBMH/PA front-end registers, SQ shader-queue registers, SX/SPI shader export and interpolator registers, and the start of TP/texture-register fields.

## APIs And Data Defined

- The public API surface is the macro naming contract `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- Shift macros provide the starting bit position for a field. Examples include `GFX_ICG_GL2C_CTRL1__TAG_PROBE_OVERRIDE__SHIFT 0x18`, `GFX_IMU_CORE_CTRL__CRESET__SHIFT 0x0`, `SQ_CONFIG__DISABLE_ILLEGAL_OPCODE_DETECTION__SHIFT 0x17`, `SPI_CONFIG_CU_MASK_CS7__CU_EN_SA1__SHIFT 0x10`, and `TD_CNTL__DONE_SCOREBOARD_DEPTH__SHIFT 0x1a`.
- Mask macros provide the already-shifted bit mask. Examples include `GC_EA_CPWD_SECURE_CTRL__CREST_OFFSET_MASK 0xFFFFFF00L`, `SQ_CONFIG__DISABLE_ISC_PREFETCH_LIMITER_MASK 0x80000000L`, `SX_DEBUG_BUSY__RESERVED_MASK 0xFFFF8000L`, `SPI_GFX_CRAWLER_CONFIG__RA_PSWAVE_CREDITS_MASK 0x1C000000L`, and `TD_CNTL__DONE_SCOREBOARD_DEPTH_MASK 0xFC000000L`.
- Full-width data/address registers use `0xFFFFFFFFL` masks with shift `0`, such as CP/MES/MEC DM index data, IMU RAM data, scratch registers, indirect data, and debug-read data.
- Repeated field layouts appear throughout the chunk: CID security level maps split 16 client IDs into four-bit nibbles; SPI CU masks split SA0 and SA1 into low/high 16-bit halves; SPI lifetime/debug/status registers frequently use paired 16-bit or 8-bit lanes; watchpoint registers repeat for `SQ_WATCH0` through `SQ_WATCH3`.

Major visible register families include:

- Clock-gating override fields for GL2C and CH blocks: `GFX_ICG_GL2C_CTRL1`, `CHI_CHR_MGCG_OVERRIDE`, `ICG_CHA_CTRL`, and `ICG_CHC_CLK_CTRL`.
- CP/PSP/security fields: DM index address/data registers, `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GC_EA_CPWD_SECURE_CTRL`, SDP non-IO/IO security-level maps, `GRBM_SEC_CNTL`, GRBM CAM index/data, RLC secure interrupt status, and UTC bypass control.
- GFX IMU fields: C2PMSG access control, scratch, RLC RAM index/address/data, core and reset control, D-RAM/I-RAM access, and bootloader address/size fields.
- GRBMH and PA/GE front-end fields: GRBMH control/status, foreground clock-gating targets, soft reset, read error, invalid pipe, shader-array disables, rate controls, PA/CL/SU/SC/PH debug and FIFO fields.
- SQ fields: shader queue configuration, SQC configuration, LDS configuration, random wave priority, SQG status, FIFO sizes, DSM controls, thread trace configuration, SP configuration, arbitration, dynamic VGPR, host trap status, GL1X controls, snapshot control, shader-rate config, interrupt controls, watchpoints, indirect index/data, command fields, and SQC miscellaneous configuration.
- SX/SPI fields: SX debug busy groups, SPI max wave ID, scratch address status, GFX and debug controls, EDC count, debug busy state, CU enable masks for PS/GFX/HP3D/CS, wave lifetime controls/status, WGP work pending, CREST mode, load-balancer counters and masks, GDS credits, export/scoreboard buffer sizes, wave active counters, trap-screen base registers, crawler configs, and related debug reads.
- TP/TA/Td start: `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_CNTL2`, `TD_SCRATCH`, `TA_CNTL`, and the beginning of `TA_CNTL_AUX`.

## Control Flow

There is no executable control flow in this chunk. The macros influence driver behavior through compile-time expansion in MMIO helper code.

The typical consuming flow is:

1. GC 12 driver code includes `gc_12_0_0_offset.h` for register offsets and this file for field definitions.
2. Code reads a register with helpers such as `RREG32_SOC15()` or builds a write/update value for `WREG32_SOC15()`/register-update helpers.
3. Callers use a `*_MASK` macro to clear or select the field and a matching `*__SHIFT` macro to position a value.
4. The resulting register value controls hardware state such as clock gating, security overrides, IMU reset/RAM access, shader queue behavior, work distribution, debug/trap controls, and texture unit behavior.

Because these are generated constants, a bad bit position changes runtime control flow indirectly: the driver can enable the wrong hardware field, fail to poll the intended status bit, or corrupt adjacent fields while preserving normal C compilation.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware register bit layout and are used to manipulate GPU state in consumers.
- State reachable through visible macros includes GC clock-gating overrides, PSP/secure-access policy, CP/IMU indexed memory windows, GRBMH status and reset state, shader-array and PA/GE front-end behavior, SQ/SQC/LDS arbitration and debug state, SPI CU masks and wave scheduling/debug counters, trap-screen address programming, crawler configuration, and TD/TA texture data behavior.
- Many fields are control bits with hardware-wide impact, for example secure override bits, reset bits, clock-gating override bits, illegal-instruction detection disables, CU enable masks, and deterministic-texture-operation controls.
- Several groups are read/status oriented, such as busy/status/debug-read registers and lifetime/active counters. Consumers must treat those as observational state rather than write configuration even though this header only exposes masks and shifts.

## Dependencies

- Direct GC 12 users include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `mes_v12_0.c`, `soc24.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`, and `kfd_device_queue_manager_v12.c`, all of which include this generated mask header or the matching offset header.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`. It provides `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` definitions for registers whose fields are described here.
- Register access depends on AMDGPU/SOC15 helper macros and local register-update helpers that combine `reg*` offsets with `*_MASK` and `*__SHIFT` constants.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c` visibly uses GC 12 IMU and TD-related register names; for example, it accesses `regGFX_IMU_CORE_CTRL` and applies an IMU RLC RAM golden value for `regTD_CNTL`.
- Adjacent generated GC revisions, especially `gc_12_1_0_sh_mask.h` and `gc_11_*_sh_mask.h`, define similar fields and are useful comparison points, but this file is the GC 12.0.0 contract.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a shift or mask can write the wrong field or span adjacent fields without causing a compiler error.
- Shift/mask pairs must stay aligned: a mask should cover the bit range implied by its companion shift and field width. This chunk has expected unmatched pairs at the source boundaries because it starts after `GFX_ICG_GL2C_CTRL` shifts and ends before `TA_CNTL_AUX` masks.
- Macro names are part of the API. Token-pasting and field-update helpers depend on exact register, field, `__SHIFT`, and `_MASK` spelling.
- Generated empty register comments such as `//TD_DSM_CNTL` and `//TD_DSM_CNTL2` appear without local field macros. Validators must not treat those comments as missing definitions by themselves.
- Many wide or reserved masks are intentional. Examples include full-width data masks and high-bit reserved/debug masks; duplicate shapes across repeated instances are not evidence of copy/paste bugs.
- Security, reset, clock-gating, CU-mask, and illegal-opcode-detection fields are high-risk consumers. Incorrect use can affect GPU initialization, isolation, scheduling, or debug behavior.
- Manual edits are especially risky because this is generated hardware-description data. Regeneration from the authoritative register database is safer than local hand edits unless a hardware erratum explicitly requires a patch.

## Unresolved Cross-Chunk References

- Lines before 22802 contain the `GFX_ICG_GL2C_CTRL` comment and all of that register's shift macros plus early mask macros. This chunk only sees the trailing masks from `RETURN_BUFFER_OVERRIDE_MASK` through `KEY_ARRAY_OVERRIDE_MASK`.
- Lines after 25211 contain the remaining `TA_CNTL_AUX` shift macros beginning with `MINMAG_UNNORM`, all `TA_CNTL_AUX` masks, and the rest of the TP-decoded register block.
- Field use cannot be fully understood from this chunk alone. Runtime semantics require the matching offsets in `gc_12_0_0_offset.h`, the register access helpers, and the GC 12 call sites that read, write, or poll each register.
- The generator source or hardware register database that explains reserved gaps, empty register comments, field widths, and block ordering is outside this chunk.
- Neighbor chunk reports for this same oversized source file were not present at research time, so boundary continuity is inferred directly from the source lines around 22802 and 25211.
