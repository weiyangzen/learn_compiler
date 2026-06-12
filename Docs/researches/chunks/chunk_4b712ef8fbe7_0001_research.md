# Chunk Research: chunk_4b712ef8fbe7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 1-2510

## Scope

This chunk is the opening slice of the generated GFX9/GC 9.0 register-offset header. It contains the AMD MIT-style license, opens the `_gc_9_0_OFFSET_HEADER` include guard, defines three top-level SQ debug-status offsets, and then defines GC register-offset constants grouped by generated `addressBlock` comments.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover GRBM, command processor decode registers, primitive assembler/VGT/PA registers, shader queue/SQC registers, shader SPI/SX/TA/TD/TCP registers, GDS, render backend/color/depth/tile-mode registers, EA/RMI, ATC/VM L2 and VM context registers, texture/cache registers, shader context/user-data registers, compute dispatch state, and the beginning of CP GFXDEC. The chunk ends inside the `gc_cppdec` block after `mmCP_ME2_PIPE0_INT_CNTL_BASE_IDX`; later CP interrupt/status definitions continue outside the requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants hold generated register offsets, for example `mmGRBM_CNTL 0x0000`, `mmSQ_CONFIG 0x0300`, `mmVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32 0x08eb`, `mmSPI_SHADER_PGM_RSRC1_PS 0x0c0a`, and `mmCP_RB0_BASE 0x1040`.
- `mm<REGISTER>_BASE_IDX` constants select the segment in `adev->reg_offset[...]` used by SOC15 register-address helpers. In this chunk every visible `*_BASE_IDX` value is `0`.
- Lines 1-2510 contain 2,420 `#define` directives including the include guard. Excluding the guard, there are 1,210 offset-style macros and 1,209 visible `*_BASE_IDX` macros.
- `mmCP_CPF_DEBUG` at line 2496 is the only visible offset-style macro in this range without a matching `mmCP_CPF_DEBUG_BASE_IDX`; a full-file check shows no matching base-index macro elsewhere in this header.
- Several symbolic names intentionally share an offset. Examples include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR`, many SQ instruction-format/debug views at `0x037f`, SQ thread-trace word views at `0x03b0`/`0x03b1`, and CP ring aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`.

Major visible register families include:

- GRBM/global graphics block management: status, soft reset, clock gating, trap, error, RSMU, scratch, and per-shader-engine status registers.
- CP front-end/status decode: CPC/CPF/ME/MEC status, stalls, ring read pointers, queue thresholds, command index/data, ROQ/STQ/MEQ/CE queue state, and interrupt debug registers.
- PA/VGT/WD/IA setup: primitive configuration, vertex/DMA/FIFO status, UTCL1 controls, binning controls, scanner/clipper controls, and tile steering.
- SQ/SQC: shader queue configuration, memory bases/configuration, UTCL1 controls, timestamp/cmd registers, indirect index/data, instruction-format debug aliases, thread-trace word aliases, buffer/image/sampler resource words, scratch words, SQC cache controls, EDC counters, and load-balance counters.
- Shader/SPI/TA/TD/TCP blocks: SPI wave lifetime, shader-array/CU controls, trap screen addresses, shader IO/debug/EDC state, texture address/data/cache status and EDC counters.
- GDS and render backend: GDS protection/status/EDC controls, DB/CB controls, GB address/tile/macrotile mode tables, backend disable/redundancy, DCC config, and related user-visible RB masks.
- Memory/VM: RMI controls/status, ATC L2 cache controls/status/EDC, VM L2 protection/fault/identity aperture registers, VM context 0-15 controls, invalidation request/ack/address range registers, page-table base/start/end registers, shared VM apertures, AGP/frame-buffer location registers, and system aperture/default-address controls.
- TC/TCC/TCA: cache control/status, invalidation/status, banking/hash/index, probe/debug, EDC, and memory power controls.
- Shader context state: SPI shader program/user-data registers for PS, VS, GS/ES, HS/LS, common user data, program resource registers, and shader program address high/low pairs.
- Compute and CP GFXDEC: compute dispatch dimensions, starts, thread counts, scratch/resource state, static thread management, dispatch tba/tma, AQL/DFY/debug controls, ring buffer base/control/read/write pointers, doorbell ranges, interrupt status/control, VMID, ECC, power, and CP pipe interrupt controls.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data used by C code through SOC15 register-access helpers.

The typical consuming flow is:

1. A GFX9 source file includes `gc/gc_9_0_offset.h` and the matching `gc/gc_9_0_sh_mask.h`.
2. Code passes a symbolic register macro to helpers such as `SOC15_REG_OFFSET(GC, 0, mmCP_RB0_BASE)`, `RREG32_SOC15(GC, 0, mmVM_L2_STATUS)`, or `WREG32_SOC15(GC, 0, mmCP_RB_WPTR, value)`.
3. `SOC15_REG_OFFSET` expands to `adev->reg_offset[ip##_HWIP][inst][reg##_BASE_IDX] + reg`, so both the numeric offset and the paired base-index macro participate in address construction.
4. The computed MMIO address is read, written, added to a register table, or embedded into ring/packet setup code.

This header therefore affects behavior indirectly. A wrong offset or base index can redirect graphics initialization, VM programming, CP ring setup, KFD queue/MQD setup, shader context programming, cache invalidation, interrupt handling, or debug/status polling to the wrong hardware register while still compiling.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time address data for GC MMIO registers.
- Hardware state reached by consumers includes GRBM selection/status, CP rings and queues, MEC/ME/CPC/CPF state, VM page-table and invalidation state, shader program/user-data state, compute dispatch state, cache/TCC/ATC controls, tile-mode/RB configuration, GDS state, interrupt enables/status, doorbells, scratch/debug registers, power/clock controls, and EDC/ECC counters.
- The generated `*_BASE_IDX` values are part of the state-addressing contract. Even though all visible values are `0`, consumers still token-paste and require the paired macro names.
- Duplicate offsets are semantic aliases or alternate register views, not necessarily collisions. Consumers may choose one alias based on ring generation, shader stage, indexed debug view, or legacy naming compatibility.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and several PSP/powerplay files.
- The matching bitfield dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`; this chunk supplies offsets and base indexes, not masks, shifts, or field meanings.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h` supplies default values for some registers in the same GC 9.0 register map.
- SOC15 address construction depends on `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and offset variants.
- Runtime address bases come from `adev->reg_offset`, initialized through SOC15 ASIC-specific base setup such as `vega10_reg_base_init`, `vega20_reg_base_init`, `arct_reg_base_init`, and related paths declared in `soc15.h`.
- Neighbor generated GC offset headers such as `gc_9_1_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_1_offset.h`, `gc_10_1_0_offset.h`, and `gc_10_3_0_offset.h` are comparison points but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset can silently redirect MMIO access to a different register or reserved address.
- Macro names are API. Token-pasting users require exact `mm` names and exact `_BASE_IDX` companion names; spelling, stage suffixes, and instance numbers are not cosmetic.
- `mmCP_CPF_DEBUG` is a generated exception without a visible `*_BASE_IDX` partner. Code using `SOC15_REG_OFFSET(GC, 0, mmCP_CPF_DEBUG)` would not compile unless a local base-index alias is supplied elsewhere.
- The chunk boundary cuts through `gc_cppdec`; validators should expect the CP pipe interrupt/status sequence to continue in the next chunk, starting after `mmCP_ME2_PIPE0_INT_CNTL_BASE_IDX`.
- Shared offsets must be preserved. Aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, SQ debug word views, and thread-trace word views may be intentionally consumed under different semantic names.
- Repeated VM context and invalidate-engine runs encode array-like hardware layout through explicit macro names. Off-by-one edits in these sequences would still look regular but program the wrong VM context or invalidate engine.
- Register families mix control, status, debug, privilege, error, EDC/ECC, and memory aperture state. A consumer must know read/write permissions and side effects from the matching mask/default docs or hardware spec; offsets alone do not encode safe access semantics.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2510 are not a standalone complete header.
- Because the file is generated, manual edits are high risk unless tied to an authoritative hardware register database or documented ASIC-specific correction.

## Unresolved Cross-Chunk References

- The remainder of `gc_9_0_offset.h` after line 2510 contains the rest of `gc_cppdec`, later GC address blocks, indirect/indexed register definitions, and the closing `#endif`.
- Field-level semantics require `gc_9_0_sh_mask.h`; this chunk cannot determine bit meanings, reset values, write-one-to-clear behavior, or access restrictions.
- Default/reset values require `gc_9_0_default.h` and are not present in this offset chunk.
- Absolute MMIO addresses cannot be resolved from this header alone because `adev->reg_offset[GC_HWIP][inst][segment]` is initialized elsewhere.
- Runtime behavior is implemented outside this chunk in GFX9, GFXHUB, KFD/MQD, virtualization, PSP, and power-management code. This chunk only supplies the symbolic address inputs to those paths.
- The generator or source register database explaining gaps, aliases, missing `mmCP_CPF_DEBUG_BASE_IDX`, and block ordering is not visible in this chunk.
