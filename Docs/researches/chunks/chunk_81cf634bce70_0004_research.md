# Chunk Research: chunk_81cf634bce70_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 7474-9957

## Scope

This chunk is a generated AMD GC 12.0.0 register-offset header slice. It defines C preprocessor constants for Graphics Core register offsets and matching `_BASE_IDX` selector constants. The range contains no executable code, structs, enums, inline helpers, masks, shifts, or reset/default values.

The slice starts in the tail of a previous SPI address block at `regSPI_LB_DATA_PERWGP_WAVE_CS_BASE_IDX` and continues through Shader Processor Interpolator status/trap/crawler registers. It then covers complete or mostly complete address blocks for texture decode, render backend decode, RMI, UTCL1, shader stage state, SPI pipe controls, TCP watches, RAS signatures, a large `gfxdec0` context/state register block, PF/VF and PF-only virtualization/control blocks, GL1 controls, SE CAC controls, and the beginning of SE performance counter offsets. The chunk ends at `regSX_PERFCOUNTER0_LO`; the corresponding `regSX_PERFCOUNTER0_LO_BASE_IDX` and later perf-counter registers are outside this requested range.

## APIs And Data Defined

- Public surface is 2,404 `#define reg...` directives in the requested range: 1,202 offset macros and 1,202 `_BASE_IDX` companion macros.
- Offset macros use the pattern `reg<REGISTER_NAME> <hex_offset>`.
- Base-index macros use the pattern `reg<REGISTER_NAME>_BASE_IDX <index>`.
- Visible `_BASE_IDX` values are only `0` and `1`: 270 base-index macros use `0`, mostly the continued SPI/tile/texture/render-backend blocks; 932 use `1`, mostly RMI and later SE/global blocks.
- These macros are intended to be paired with SOC15 register helpers that combine GC IP, instance, base index, and register offset into an MMIO address.
- There are no bitfield encodings here. Field masks and shifts live in the matching `gc_12_0_0_sh_mask.h`; reset/default values live in matching default headers where generated for this ASIC family.

Visible address blocks and offset spans:

- Continued previous SPI block: `regSPI_WF_ACTIVE_COUNT_GFX 0x1288` through `regSPI_CS_CRAWLER_CONFIG 0x1297`, plus the first line's `_BASE_IDX` for `regSPI_LB_DATA_PERWGP_WAVE_CS`.
- `gc_gfx_se_gfx_se_tpdec`, base `0x9400`: TD/TA texture/depth decode control/status/scratch registers from `regTD_CNTL 0x12c5` through `regTA_SCRATCH 0x1304`.
- `gc_gfx_se_gfx_se_rbdec`, base `0x9800`: DB/CB/GB render-backend debug, credits, watermarks, arbitration, backend map, cache, and hardware control registers from `regDB_DEBUG 0x13ac` through `regCB_CACHE_EVICT_POINTS 0x142e`.
- `gc_gfx_se_gfx_se_spipdec2`, base `0x9c80`: `regSPI_PQEV_CTRL 0x14c0` and `regSPI_EXP_THROTTLE_CTRL 0x14c3`.
- `gc_gfx_se_rmi_gfx_se_rmidec`, base `0x2e200`: RMI general control/status, subblock status, XBAR, UTCL1/UTC, formatter, scoreboard, clock, mux, data-credit, redundancy, and CAC registers from `regRMI_GENERAL_CNTL 0x1880` through `regCC_RMI_REDUNDANCY 0x18a2`.
- `gc_gfx_se_gfx_se_utcl1dec`, base `0x9fb0`: UTCL1 control/status offsets from `regUTCL1_CTRL_1 0x158c` through `regUTCL1_STATUS 0x1594`.
- `gc_gfx_se_gfx_se_shdec`, base `0xb000`: 145 shader-stage/SPI/SQ/SX/SQC/GDS constants from shader program checksums, wave limits, LDS, scratch, TBA/TMA, user data, and accumulator state through `regSPI_SHADER_USER_ACCUM_LSHS_3 0x1ad5`.
- `gc_gfx_se_gfx_se_spipdec`, base `0xc700`: SPI arbitration, config, debug, WGP/CU availability, GDS credits, wave counts, event control, and save/restore status from `regSPI_ARB_PRIORITY 0x1f60` through `regSPI_SAVE_RESTORE_STATUS 0x1f75`.
- `gc_gfx_se_gfx_se_tcpdec`, base `0xca80`: TCP watchpoint address/control offsets for watch slots 0-3 from `regTCP_WATCH0_ADDR_H 0x2048` through `regTCP_WATCH3_CNTL 0x2053`.
- `gc_gfx_se_gfx_se_rasdec`, base `0xce00`: RAS signature controls, masks, seeds, and per-unit signatures from `regRAS_SIGNATURE_CONTROL 0x2120` through `regRAS_GE_SIGNATURE1 0x214d`.
- `gc_gfx_se_gfx_se_gfxdec0`, base `0x28000`: 531 graphics context/render-state offsets from `regDB_RENDER_CONTROL 0x0000` through `regCB_MEM7_INFO 0x03c7`.
- `gc_gfx_se_gfx_se_pfvf_padec`, base `0x2a500`: PF/VF PA/SC VRS, centroid, conservative rasterization, shader control, AA, raster, binner, and memory-scope offsets from `regPA_SC_VRS_SURFACE_CNTL 0x0940` through `regSC_MEM_SCOPE 0x0965`.
- `gc_gfx_se_gfx_se_pfvf_sqdec`, base `0x2a780`: PF/VF SQ runtime, trap, scratch, TBA/TMA, and VMID state from `regSQ_RUNTIME_CONFIG 0x09e0` through `regSQ_SHADER_TMA_HI 0x09e9`.
- `gc_gfx_se_gfx_se_pfonly_spidec`, base `0x2e500`: PF-only SPI debug/context-save controls from `regSPI_CDBG_SYS_GFX 0x1940` through `regSPI_COMPUTE_WF_CTX_SAVE_STATUS 0x194e`.
- `gc_gfx_se_gfx_se_pfonly_utcl1dec`, base `0x2e600`: PF-only UTCL1 control, perf, and identity-mode offsets from `regUTCL1_CTRL_0 0x1980` through `regUTCL1_IDENTITY_MODE7 0x198e`.
- `gc_gfx_se_gfx_se_pfonly_tcpdec`, base `0x2e680`: PF-only TCP invalidate, status/control, stale, debug, and arbitration offsets from `regTCP_INVALIDATE 0x19a0` through `regTCP_ARB 0x19a8`.
- `gc_gfx_se_gfx_se_pfonly2_spidec`, base `0x2f000`: SPI per-CU resource reserve and enable offsets for CUs 0-15 from `regSPI_RESOURCE_RESERVE_CU_0 0x1c00` through `regSPI_RESOURCE_RESERVE_EN_CU_15 0x1c1f`.
- `gc_gfx_se_gfx_se_gfxudec`, base `0x30000`: VGT/PA/SPI user-mode or late graphics state offsets, including TF rings, GS instance count, primitive filtering, NGG controls, small-primitive filter controls, and SPI launch controls from `regVGT_TF_RING_SIZE 0x224e` through `regSPI_GRP_LAUNCH_GUARANTEE_CTRL 0x244b`.
- `gc_gfx_se_gfx_se_gl1dec`, base `0x33400`: GL1, GL1A, GL1C, GL1I, GL1X, GL1XA, GL1XC, and GL1XI cache/control offsets from `regGL1_ARB_CTRL 0x2d00` through `regGL1XC_CTRL2 0x2d4d`.
- `gc_gfx_se_gfx_se_pfonly_secacdec`, base `0x33a00`: SE CAC PF-only controls, weights, override, EDC counter, clock counter, and indirect access offsets from `regSE_CAC_CTRL_1 0x2e80` through `regSE_CAC_IND_DATA 0x2f7f`.
- `gc_gfx_se_gfx_se_perfddec`, base `0x34000`: initial performance counter offsets for GE2, GRBMH, PA_SU, PA_SC, SPI, PC, SQ, SQG, and the first SX low counter from `regGE2_SE_PERFCOUNTER0_LO 0x30b4` through `regSX_PERFCOUNTER0_LO 0x3240`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data consumed by macro expansion.

The normal consuming flow is:

1. A GC 12.0.0 implementation includes `gc/gc_12_0_0_offset.h` with the matching GC 12.0.0 mask/default headers.
2. Driver code names a `reg...` macro in a SOC15 helper such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, or related RLC/XCC accessors.
3. The helper uses the register's offset plus the generated `_BASE_IDX` and IP instance selection to compute the hardware address.
4. If fields are needed, the caller combines the offset macro with masks/shifts from `gc_12_0_0_sh_mask.h`.

Concrete visible consumers in this repository include `gfx_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, and `imu_v12_0.c`, all of which include `gc/gc_12_0_0_offset.h`. Within this chunk, the TCP watchpoint offsets are directly used by `amdgpu_amdkfd_gfx_v12.c` to compute `TCP_WATCH_STRIDE` and program watchpoint registers relative to `regTCP_WATCH0_ADDR_H`.

## State And Data Effects

- The chunk itself creates no mutable state and performs no reads or writes.
- It defines compile-time constants that identify hardware register locations.
- Runtime state affected by consumers includes shader program/checksum and user-data state, SPI arbitration and save/restore status, TCP watchpoints, RAS signature collection, depth/color/render-backend setup, viewport/scissor/clip/VRS/AA/rasterization state, color target metadata, PF/VF trap and identity controls, per-CU SPI resource reservation, GL1 cache controls, SE CAC telemetry/weights, and hardware performance counters.
- The `_BASE_IDX` values are part of the address contract. A register offset with the wrong base index can still compile but address a wrong block or instance.
- Several offset sequences encode array-like hardware state: 16 viewports/scissors, 6 user clip planes with X/Y/Z/W components, 8 color targets, 8 memory info registers, 16 SPI resource reservation entries, and multiple low/high performance counters. Consumers often rely on these arithmetic patterns.

## Dependencies

- Matching field header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`.
- Matching generated default/value headers for GC 12.0.0 where available; this offset header alone does not define reset values.
- SOC15/IP base-address machinery in AMDGPU register access helpers, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_RLC`, `WREG32_FIELD15`, and XCC-aware variants.
- AMDGPU GC 12 users that include this header: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, and `imu_v12_0.c`.
- Neighbor generated offset headers such as `gc_12_1_0_offset.h`, `gc_11_5_0_offset.h`, and `gc_11_0_0_offset.h` contain similar register names and are useful for comparison, but must not be mixed into GC 12.0.0 programming.
- The authoritative register database or generator that produced block ordering, base addresses, and omissions is outside this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-digit change to an offset or base index can silently redirect MMIO accesses while preserving C compilation.
- Macro names are ABI-like within the driver source. Token-pasting, direct references, and version-specific include sets depend on exact `reg` prefixes, suffixes, instance numbers, and `_BASE_IDX` names.
- Offset/mask/default headers must stay synchronized by ASIC generation. Pairing a GC 12.0.0 offset from this chunk with a GC 12.1 or GC 11 mask can produce plausible but wrong register programming.
- Partial chunk boundaries are risky for automated summaries: line 7474 is only a `_BASE_IDX` companion for a prior offset, and line 9957 is only the offset half of `regSX_PERFCOUNTER0_LO`.
- Aliased offsets are intentional in this generated style. For example, `regGB_ADDR_CONFIG` and `regGB_ADDR_CONFIG_1` both map to `0x13de`; these should not be deduplicated without checking the hardware contract.
- Array-like register families must preserve stride and ordering. TCP watchpoint code computes stride from adjacent watch registers; viewport, color target, CU reserve, and perf-counter loops may rely on comparable generated regularity.
- PF/VF, PF-only, and user/context blocks have different access semantics even when register names are similar. Moving a macro between blocks or changing `_BASE_IDX` can break virtualization isolation or privileged programming paths.
- Manual edits are high risk because this is generated hardware data. Regeneration from the source register database is safer unless a patch documents a specific hardware correction.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of the SPI block and the offset for `regSPI_LB_DATA_PERWGP_WAVE_CS`, whose `_BASE_IDX` appears as the first line here.
- The next chunk contains `regSX_PERFCOUNTER0_LO_BASE_IDX`, remaining SX/TA/TD/TCP/DB/CB/GL1/SQ/SQC performance counters, and any later blocks after the requested range.
- Field-level meaning for every register requires `gc_12_0_0_sh_mask.h`, outside this chunk.
- Runtime semantics of programming these offsets require AMDGPU consumer code in GFX, KFD, MES, SDMA, GFXHUB, IMU, reset, virtualization, RAS, and performance-counter paths.
- The register generator/database that explains base-address numbering, duplicate aliases, reserved gaps, and generated block partitioning is not visible in this chunk.
