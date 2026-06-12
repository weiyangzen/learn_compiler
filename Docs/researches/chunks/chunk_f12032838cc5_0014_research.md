# Chunk Research: chunk_f12032838cc5_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 32574-35101

## Scope

This chunk is part of a generated AMD GC 12.0.0 register field mask header. It defines C preprocessor constants for register bit positions and masks using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, structs, executable statements, or local algorithms in this range; the API is the macro namespace consumed by AMDGPU/KFD code and register programming helpers.

The range starts in the middle of the `SQ_DEBUG_STS_GLOBAL` register definition, containing only three `_MASK` definitions for fields whose `_SHIFT` definitions are immediately before the chunk. It ends after `TCP_PERFCOUNTER3_LO`, before the paired `TCP_PERFCOUNTER3_HI` and TCP perf filter definitions that follow.

## Address Blocks And Register Families

Visible address block markers:

- `gc_gfx_se_gfx_se_pfonly_spidec` at line 32629.
- `gc_gfx_se_gfx_se_pfonly_utcl1dec` at line 32876.
- `gc_gfx_se_gfx_se_pfonly_tcpdec` at line 33166.
- `gc_gfx_se_gfx_se_pfonly2_spidec` at line 33316.
- `gc_gfx_se_gfx_se_gfxudec` at line 33607.
- `gc_gfx_se_gfx_se_gl1dec` at line 33934.
- `gc_gfx_se_gfx_se_pfonly_secacdec` at line 34339.
- `gc_gfx_se_gfx_se_perfddec` at line 34792.

Before the first visible address block, the chunk completes part of `gc_gfx_se_gfx_se_pfvf_sqdec` content: `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, `SQ_SHADER_TBA/TMA_LO/HI`.

## API Surface

The chunk contributes about 2,147 macro definitions. They are compile-time constants for packing and extracting fields from 32-bit hardware registers. Callers normally combine a value with `FIELD__SHIFT`, mask it with `FIELD_MASK`, and write/read the register named in the paired offset header.

Important macro groups:

- SQ/debug and shader memory setup: `SQ_DEBUG_STS_GLOBAL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, `SQ_SHADER_TBA_*`, and `SQ_SHADER_TMA_*`. `SH_MEM_CONFIG` includes address mode, alignment mode, F8 mode, initial instruction prefetch, and `ICACHE_USE_GL1`.
- SPI debug/control: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, `SPI_RESET_DEBUG`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, `SPI_CONFIG_CNTL*`, `SPI_GS_THROTTLE_CNTL*`, `SPI_ATTRIBUTE_RING_*`, `SPI_SQG_EVENT_CTL`, and launch guarantee registers.
- UTCL1 and GCRD controls: `UTCL1_CTRL_0`, `UTCL1_CTRL_2`, `UTCL1_FIFO_SIZING`, `UTCL1_IDENTITY_MODE0` through `UTCL1_IDENTITY_MODE7`, `UTCL1_UTCL0_INVREQ_DISABLE`, `GCRD_SA*_TARGETS_DISABLE`, and `GCRD_CREDIT_SAFE`.
- TCP controls: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `TCP_CREDIT`, `TCP_COMPRESSION_CNTL`, and `TCP_ARB`.
- Per-CU SPI resource reservations: `SPI_RESOURCE_RESERVE_CU_0` through `_15` and `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15`, with fields for VGPR, SGPR, LDS, waves, barriers, and enables.
- Graphics user-decode registers: tessellation/ring setup (`VGT_TF_RING_SIZE`, `VGT_HS_OFFCHIP_PARAM`, `GE_*_RING_*`), line stipple and screen extents, P3D/HP3D/trap screen controls, SQ thread trace userdata, SQC cache controls, TA BC base addresses, DB occlusion counters, and SPI/GS throttle/configuration.
- GL1/GL1X cache and UTCL0 controls: `GL1_ARB_CTRL`, `GL1_DRAM_BURST_*`, `GL1A_*`, `GL1X_*`, `GL1XA_*`, `GL1C_*`, `GL1XC_*`, including compression mode, compressor override, credits, status, retry, and control fields.
- SE CAC/DIDT power/thermal accounting: `SE_CAC_CTRL_*`, `SE_CAC_*` window and override registers, `DIDT_EDC_*`, and many `SE_CAC_WEIGHT_*` registers for TA, TD, TCP, SQ, SP, LDS, SQC, CU, BCI, CB, DB, SX, GL1C/GL1XC, SPI, PC, PA, SC, and GE contribution weights.
- Perf counter data registers: `GE2_SE`, `GRBMH`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, and TCP low/high perf counter data registers. Most define full-width `PERFCOUNTER_LO` or `PERFCOUNTER_HI` fields with mask `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. Build-time control is limited to the surrounding file include guard. All behavior arises in consumers that include this header and use the macros to form register values.

The implicit data flow is:

1. Consumer code includes `gc_12_0_0_sh_mask.h`.
2. Consumer code also uses register offsets/base indices from `gc_12_0_0_offset.h`.
3. Consumer code constructs values with `value << REGISTER__FIELD__SHIFT`, constrains them with `REGISTER__FIELD_MASK`, and writes or interprets MMIO/indirect register values.

## State Modeled

The state represented here is hardware register state for the GC 12.0.0 graphics shader engine:

- Shader memory configuration and trap handler address state.
- SQ/SPI debug state, wave stall controls, trap enable state, and reset debug inhibition state.
- TCP, UTCL1, GL1, and GL1X cache, invalidation, compression, credit, retry, and status state.
- Per-CU resource reservation state for SPI scheduling.
- Graphics pipeline ring, trap screen, line stipple, occlusion, and thread trace userdata state.
- CAC/DIDT control, throttling, overflow, power delta, and per-block activity weighting state.
- Performance counter readback state across shader, geometry, primitive assembly, scan converter, texture, depth, TCP, GL-related, and SQG blocks.

Because these are masks and shifts only, the current values of that hardware state are not stored in this file.

## Dependencies

Primary dependency is the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`, which provides `reg*` register addresses and `_BASE_IDX` macros for the same register names. Examples visible in the offset header include `regSQ_DEBUG_STS_GLOBAL`, `regSH_MEM_CONFIG`, `regSPI_SHADER_RSRC_LIMIT_CTRL`, `regTCP_CNTL`, `regGL1C_CTRL`, `regDIDT_EDC_CTRL`, many `regSE_CAC_WEIGHT_*` entries, `regPA_SC_PERFCOUNTER*`, and `regTCP_PERFCOUNTER3_LO`.

Direct include consumers in the repository include GC 12 AMDGPU/KFD sources such as `amdgpu/gfx_v12_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/gfxhub_v12_0.c`, `amdgpu/imu_v12_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, `amdkfd/kfd_mqd_manager_v12.c`, and `amdkfd/kfd_device_queue_manager_v12.c`.

Observed direct macro use from this chunk includes `SH_MEM_CONFIG__ADDRESS_MODE__SHIFT`, `SH_MEM_CONFIG__ALIGNMENT_MODE__SHIFT`, `SH_MEM_CONFIG__INITIAL_INST_PREFETCH__SHIFT`, and related `SH_MEM_CONFIG` fields in GC 12 AMDGPU/KFD setup paths.

## Risks

- Field constants are hardware ABI. A wrong mask, wrong shift, or swapped register family silently programs incorrect hardware bits and can affect hangs, cache coherency, performance counter accuracy, scheduling, throttling, or trap/debug behavior.
- The chunk starts and ends on partial register-family boundaries. Reviewing this chunk alone cannot validate the full `SQ_DEBUG_STS_GLOBAL` definition or the full TCP perf counter/filter sequence.
- Many similarly named macro families differ only by suffix, index, or block variant, for example `GL1C` vs `GL1XC`, `GL1A` vs `GL1XA`, `SPI_RESOURCE_RESERVE_CU_N` vs `SPI_RESOURCE_RESERVE_EN_CU_N`, and perf counter `_LO` vs `_HI`. Mechanical edits are high risk.
- Full-width masks use `0xFFFFFFFFL`. On normal kernel targets this is expected for 32-bit register fields, but consumers must still use appropriate unsigned-width operations when shifting and masking values.
- Several control registers contain debug, reset-disable, stall, throttling, CAC, and DIDT controls. Misuse can hide real faults, perturb performance measurements, or interfere with reset/recovery paths.
- Some registers are PF-only or PF/VF scoped by address block name. Consumers must respect virtualization/access constraints outside this header.

## Unresolved Cross-Chunk References

- `SQ_DEBUG_STS_GLOBAL` starts before line 32574. The `_SHIFT` macros for `BUSY`, `INTERRUPT_BUSY`, `WAVE_LEVEL_SA0`, and `WAVE_LEVEL_SA1`, plus the `BUSY_MASK`, are outside this chunk.
- `TCP_PERFCOUNTER3_LO` is the last complete register in this chunk. `TCP_PERFCOUNTER3_HI` and subsequent `TCP_PERFCOUNTER_FILTER*` definitions begin after line 35101.
- The preceding chunk likely contains the address block marker for the SQ PF/VF decode section and earlier SQ register definitions.
- Later chunks are needed to understand perf counter select/filter registers that pair with the counter data registers listed here.
- Runtime semantics for legal field values, reset defaults, and sequencing are not present in this mask header; they must come from GC 12 hardware documentation, generated register metadata, driver programming code, or the paired offset/default headers if available.
