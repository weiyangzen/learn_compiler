# Chunk Research: chunk_92c7d99cc7bd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 25191-27647

## Scope

This chunk is a contiguous slice of a generated AMD GPU register field mask header for GC 12.1. It contains only preprocessor comments and `#define` constants for register bit shifts and masks. There are no functions, structs, enums, inline helpers, storage objects, or runtime branches in the requested range.

The range starts in the middle of the `SX_DEBUG_BUSY_9` register block, covering only the trailing mask definitions for bank busy bits. It then covers complete field definitions for several SPI, TD/TA, DB/CB, RMI, UTCL1, and shader-program register blocks. The chunk ends in the middle of `SPI_SHADER_PGM_RSRC1_HS`: it includes all visible shift definitions and the first two mask definitions, while the remaining masks and the next HS resource register continue after line 27647.

## APIs And Data Contract

The exported interface is the C preprocessor namespace consumed by AMDGPU/KFD driver code. Each register field is encoded with one or both of these generated macros:

- `<REGISTER>__<FIELD>__SHIFT`: the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK`: the 32-bit field mask, usually emitted with an `L` suffix.

This header is designed for token-pasting helper macros such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(orig_val, reg, field, field_val)`, and `REG_GET_FIELD(value, reg, field)` from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`. For example, `REG_SET_FIELD(x, SPI_SHADER_PGM_RSRC1_PS, VGPRS, v)` expands through the `SPI_SHADER_PGM_RSRC1_PS__VGPRS__SHIFT` and `SPI_SHADER_PGM_RSRC1_PS__VGPRS_MASK` constants defined in this file.

The matching register-address contract is outside this file. The sibling `gc_12_1_0_offset.h` file defines `reg...` offsets such as `regSX_DEBUG_BUSY_10`, `regSPI_PS_MAX_WAVE_ID`, `regTD_CNTL`, `regDB_DEBUG`, `regRMI_GENERAL_CNTL`, `regUTCL1_CTRL_1`, and `regSPI_SHADER_PGM_RSRC1_HS`. Driver code needs both the offset header and this mask header to form correct MMIO register accesses.

Major register groups visible in this chunk include:

- `SX_DEBUG_BUSY_9` tail masks and the full `SX_DEBUG_BUSY_10` block for shader export busy/debug status.
- SPI debug, scratch, DSM/EDC, CU mask, crawler, lifetime, wave-count, trap-screen, load-balancer, and shader user-data/resource registers.
- `TD_*` and `TA_*` texture/depth or texture-address front-end control/status/debug fields.
- `DB_*`, `CB_*`, `CC_RB_*`, and `GB_*` depth/color/backend, address-configuration, cache, arbitration, clock-gating, and debug fields.
- `RMI_*` and `UTCL1_*` memory-interface, crossbar, UTCL1, scoreboard, XNACK, formatter, and status fields.
- Pixel, geometry, ESGS, and hull shader program resource, user-data, meshlet, request-control, and output-configuration fields.

Many data registers expose a single `DATA` or `MEM_BASE` field with mask `0xFFFFFFFFL`. Control/status registers expose packed bitfields where the mask must be used with the paired shift.

## Control Flow

There is no local control flow. The chunk influences runtime behavior only through compile-time macro expansion in consumers. The typical flow is:

1. A GC 12.1 AMDGPU or KFD source file includes `gc/gc_12_1_0_sh_mask.h`, usually along with related GC 12.1 offset definitions.
2. The source builds register values with helpers such as `REG_SET_FIELD`, extracts status with `REG_GET_FIELD`, or masks bits directly.
3. MMIO access helpers such as `WREG32`, `RREG32`, `WREG32_FIELD`, or SOC15-specific register helpers write or read the register identified by an offset macro from the offset header.
4. These constants determine which bits are preserved, cleared, shifted, interpreted as status, or programmed into hardware.

Because all behavior is mediated by macro expansion, mistakes in this chunk become compile-time constants in the driver. There are no local validation checks, range checks, or assertions in the header.

## State And Semantics

The state represented here is hardware register layout, not software-owned mutable state. Semantics are positional: a field name is meaningful only if its shift and mask match the GC 12.1 hardware specification and the corresponding address macro.

Important semantic clusters in this range:

- Debug and busy status fields, such as `SX_DEBUG_BUSY_10`, `SPI_DEBUG_BUSY`, `SPI_SLAVE_DEBUG_BUSY`, `TD_STATUS`, `TA_STATUS`, `DB_DEBUG*`, `RMI_GENERAL_STATUS`, and `UTCL1_STATUS`, expose pipeline/internal block activity and diagnostic signals.
- Programming/control fields, such as `SPI_GFX_CNTL`, `SPI_DEBUG_CNTL*`, `SPI_CONFIG_*`, `SPI_CREST_MODE`, `DB_EXCEPTION_CONTROL`, `DB_MEM_CONFIG`, `CB_HW_CONTROL*`, `RMI_*_CNTL`, and `UTCL1_*`, control GPU block behavior, debug options, arbitration, crediting, cache/clock-gating behavior, or memory-interface policy.
- Shader program fields, such as `SPI_SHADER_PGM_RSRC1_PS`, `SPI_SHADER_PGM_RSRC2_PS`, `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, and the beginning of `SPI_SHADER_PGM_RSRC1_HS`, define packed shader resource configuration including VGPR/SGPR counts, priority, float mode, privilege/debug/performance flags, LDS size, user SGPR counts, shared VGPR count, and related stage-specific controls.
- The repeated `SPI_SHADER_USER_DATA_*` and `SPI_SHADER_USER_ACCUM_*` macros expose stage-specific user data or contribution fields; their repeated structure is intentional and depends on exact register numbering from the offset header.

The line range includes several address-block comments. They identify the hardware decode region being described: the chunk moves from a CPWD/SDMA/SPI-adjacent region into `gfx_se_tpdec`, then `gfx_se_rbdec`, `gfx_se_spipdec2`, `gfx_se_rmidec`, `gfx_se_utcl1dec`, and finally `gfx_se_shdec`.

## Dependencies

Visible and nearby dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, which supplies the paired register offsets for the field macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD`, and `WREG32_FIELD_OFFSET`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, which provides SOC15 register access helpers that also use the `REG_FIELD_*` token-pasting contract.
- GC 12.1 consumers that include this header: `gfx_v12_1.c`, `mes_v12_1.c`, `soc_v1_0.c`, `sdma_v7_1.c`, `imu_v12_1.c`, `gfxhub_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `kfd_mqd_manager_v12_1.c`, and `kfd_device_queue_manager_v12_1.c`.
- Hardware documentation or the generator that produced this header. The chunk itself contains no derivation for why a field occupies a particular bit range.

## Risks And Edge Cases

- The chunk begins after the `SX_DEBUG_BUSY_9` shift definitions and after the first several masks for that register. A chunk-local reader sees only the tail of the block, so it cannot validate the full field set or ordering for `SX_DEBUG_BUSY_9`.
- The chunk ends before `SPI_SHADER_PGM_RSRC1_HS` is complete. Lines 27648 and later contain the remaining masks for fields already visible in this chunk, so the visible HS resource block is not a complete API surface.
- These names are consumed through token pasting. Renaming a register or field macro, changing the double-underscore convention, or omitting either the shift or mask half can break consumers at compile time.
- Wrong masks or shifts can silently program the wrong hardware bits. This is especially risky for shader resource fields, debug controls, clock-gating controls, memory-interface controls, and exception/trap-related fields because the register access code may still compile and run.
- Several fields are named `RESERVED`, `ECO_SPARE_*`, or debug-only. Software should be careful when writing them because reserved or spare bits may have ASIC-specific behavior not documented in this header.
- Full-width fields such as `DATA`, `MEM_BASE`, `CHECKSUM`, `CU_EN`, and mask values of `0xFFFFFFFFL` still depend on the correct register address and access method. A full-width mask does not make the register safe to write arbitrarily.
- The generated file lacks include-time feature guards for individual blocks inside the chunk; protection comes from using it only with the correct GC 12.1 ASIC path.

## Unresolved Cross-Chunk References

- The header guard, copyright, and earlier address blocks are outside this range.
- The complete `SX_DEBUG_BUSY_9` block starts before line 25191; earlier chunk context is needed to see all of its shift and mask pairs.
- The rest of `SPI_SHADER_PGM_RSRC1_HS` and the following `SPI_SHADER_PGM_RSRC2_HS` block continue after line 27647; later chunk context is needed for a complete HS shader resource view.
- The corresponding register offsets and base-index details are in `gc_12_1_0_offset.h`, not in this mask header chunk.
- Runtime behavior depends on driver sites that read or write these fields. This chunk identifies the constants, but the actual programming sequences, locking, sequencing constraints, and ASIC feature decisions live in the AMDGPU/KFD source files that include the header.
