# Chunk Research: chunk_1e12743db960_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 24729-27328

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 shader-mask header. It defines C preprocessor constants for register field shifts and masks, not executable code. The visible range begins with the last two masks for `CP_DEBUG_2`, then covers complete field definitions for several PF-only and graphics-user register address blocks, and ends on the `PA_SC_SCREEN_EXTENT_MIN_1` register comment before that register's fields appear in the next chunk.

The chunk contains 2,131 visible `#define` lines, 436 register-comment markers, and 11 address-block markers. The address blocks visible here are:

- `gc_pfonly_cpphqddec`
- `gc_pfonly_didtdec`
- `gc_pfonly_spidec`
- `gc_pfonly_tcpdec`
- `gc_pfonly_gdsdec`
- `gc_pfonly_utcl1dec`
- `gc_pfonly_pmmdec`
- `gc_sedcdec`
- `gc_pfonly_gccacdec`
- `gc_pfonly2_spidec`
- `gc_gfxudec`

## APIs And Data Defined

The exported API is a set of preprocessor constants named in the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers include the matching GC 11.0.0 offset header, then use these macros to construct or decode MMIO register values. The macros are compile-time data; there are no functions, structs, enums, or inline helpers in this slice.

Important field groups include:

- Command processor and queue control fields: `CP_FETCHER_SOURCE`, `CP_HPD_MES_ROQ_OFFSETS`, `CP_HPD_ROQ_OFFSETS`, `CP_HPD_STATUS0`, EOP/fence/statistics registers, scratch-register atomics, append/preop/MC read-write helpers, DMA controls for ME and PFP, IB/ST command buffer sizing, indirect draw/dispatch/index addresses, sample status, coherency controls, and `CP_ME_COHER_*` registers.
- DIDT and EDC throttling fields: `DIDT_EDC_CTRL`, `DIDT_EDC_THROTTLE_CTRL`, EDC thresholds, stall-pattern registers, status/overflow/rolling-power-delta registers, and indirect DIDT index/data registers.
- SPI/debug and shader-resource fields: `SPI_GDBG_WAVE_CNTL`, `SPI_GDBG_TRAP_CONFIG`, `SPI_GDBG_WAVE_CNTL3`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, and the `SPI_RESOURCE_RESERVE_CU_0` through `_15` plus `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` families.
- TCP, GDS, UTCL1, PMM, SEDC, and GCR fields: invalidate/status/control/debug macros, enhanced GDS behavior, UTCL1 control/FIFO/GCRD credit fields, GCR command/status/spare fields, PMM control fields, and SEDC GL1/GL2 override fields.
- GC/SE clock, power, EDC, CAC, and throttle fields: `GC_CAC_CTRL_*`, aggregate lower/upper and gfxclk-cycle counters, `GC_EDC_*`, `GC_THROTTLE_*`, PCC/PWRBRK/DIDT stall pattern controls, performance counters, CAC indirect index/data registers, and many `GC_CAC_WEIGHT_*` and `SE_CAC_WEIGHT_*` power-weight registers.
- Graphics-user drawing and indexing fields: `GRBM_GFX_INDEX`, `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, GE min/max/index/instance registers, tessellation-factor ring and memory base fields, `GE_CNTL`, stereo and user VGPR fields, geometry-shader fast-launch dimensions, GS output primitive type, line stipple state, and screen extent register starts.

Several macros define full-width masks such as `0xFFFFFFFFL` for raw address, data, threshold, counter, or base registers. Others define packed subfields where shift and mask pairs must be used together, for example `CP_ME_COHER_CNTL__*`, `GC_EDC_CTRL__*`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS__*`, `RLC_GPM_PERF_COUNT_*__*`, and `GE_CNTL__*`.

## Control Flow

There is no local runtime control flow. Inclusion of this header changes compilation by making token-pasted register field names available to C code in AMDGPU, KFD, MES, SDMA, GFXHUB, display, and related GC 11 paths.

The typical consuming flow is:

1. A GC 11 implementation source includes `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`.
2. The source reads or writes a register identified by the offset header.
3. It composes a value with one or more `*_MASK` constants and shift constants, often through AMDGPU register helpers or macros such as field-set/field-get/update helpers.
4. The resulting value controls hardware state in the command processor, shader pipe, cache/TCP/UTCL1 path, GDS, graphics register broadcast indexing, power/CAC/EDC throttling, DMA engines, or draw/index setup.

Because the chunk is pure macro data, it influences control flow only indirectly: wrong field positions can make later driver branches observe incorrect status bits, wait on the wrong completion state, program an invalid queue/DMA/coherency mode, or target the wrong shader-engine/SA/instance selection through `GRBM_GFX_INDEX`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The constants describe bit layout for mutable GPU register state controlled elsewhere.

State categories represented by this range include:

- CP queue, DMA, EOP, fence, scratch, semaphore, wait, sample, and coherency state.
- MES/HPD queue offset and status state for hardware queue dispatch.
- DIDT, EDC, PCC, PWRBRK, CAC, throttle, hysteresis, and performance-counter state used by power and clock-management paths.
- SPI debug, wave-stall, trap, shader-resource-limit, context-save, and compute-unit reservation state.
- TCP, GDS, UTCL1, PMM, GCR, and SEDC control/status/debug state.
- RLC GPM performance counter selection and enable state.
- GRBM broadcast/indexing state used to select shader engines, shader arrays, or instances.
- VGT/GE/PA state for primitive type, index type, draw index ranges, tessellation-factor memory, primitive grouping, user VGPR enablement, stereo, GS fast launch, line stipple, and screen extent setup.

The most important data invariant is that every field's mask matches its shift and field width for the GC 11.0.0 register map. Generated consumers frequently rely on exact macro names and do not validate these constants at runtime.

## Dependencies

The direct companion header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, which supplies register offsets for the same register names. Some GC 11 paths also include `gc_11_0_0_default.h` for reset/default values.

Visible include consumers in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`
- display integration files such as `amdgpu_dm_plane.c` and `amdgpu_display.c`

The macros are also structurally dependent on AMDGPU's generated-register conventions: offset macros identify the register, sh/mask macros identify fields, and register access helpers perform the actual MMIO read/modify/write operations. Similar macro names appear in other GPU-generation headers, but GC 11.0.0 values are version-specific and should not be assumed interchangeable.

## Risks And Invariants

- This is generated hardware contract data. A one-bit mask or shift error can compile cleanly while causing incorrect MMIO programming.
- Many registers are security- or privilege-sensitive PF-only blocks. Misuse of PF-only fields in VF or user-facing paths can lead to unsupported access patterns.
- Full-width masks must be treated as data fields, not as signs that a value is always safe to write without sequencing. The required ordering and allowed values live in consuming code and hardware documentation outside this chunk.
- Repeated indexed families such as `SPI_RESOURCE_RESERVE_CU_*`, `SPI_RESOURCE_RESERVE_EN_CU_*`, CAC weight groups, SE aggregate counters, scratch registers, and CP high/low address pairs are intentionally regular. Mechanical edits risk off-by-one instance names or copied masks that still compile.
- Packed address fields in high-address registers, such as `CP_APPEND_ADDR_HI`, `CP_ME_MC_WADDR_HI`, semaphore address high registers, and DMA command-address high registers, use nonuniform field layouts. Treating all high-address registers as equivalent would be unsafe.
- `GRBM_GFX_INDEX` controls broadcast and instance selection; incorrect masks or shifts can redirect later register writes to the wrong SE, SA, or instance.
- The chunk starts and ends at partial logical boundaries. A validator scoped only to these lines will see incomplete register groups for `CP_DEBUG_2` at the start and `PA_SC_SCREEN_EXTENT_MIN_1` at the end.
- Because these are macros, duplicate names across included ASIC-generation headers can collide if incompatible generation headers are included in the same translation unit without the expected AMDGPU include discipline.

## Unresolved Cross-Chunk References

- Lines before 24729 contain the beginning of `CP_DEBUG_2`, including the shifts and earlier masks for the register whose final two masks appear at this chunk's start.
- Chunk 0010 also likely contains earlier CP debug/register definitions that provide context for the initial `CP_DEBUG_2` tail.
- Lines after 27328 contain the fields for `PA_SC_SCREEN_EXTENT_MIN_1`, the paired `PA_SC_SCREEN_EXTENT_MAX_1`, subsequent PA/SC/graphics register masks, and the eventual closing of the generated header.
- The matching offset definitions, default values, and all actual register access sites are outside this chunk, so absolute addresses, reset behavior, sequencing, and runtime safety cannot be proven from this slice alone.
- The generated source database for GC 11.0.0 register definitions is not present in this chunk; gaps, reserved fields, and field-width choices must be treated as authoritative generated output unless checked against that external source.
