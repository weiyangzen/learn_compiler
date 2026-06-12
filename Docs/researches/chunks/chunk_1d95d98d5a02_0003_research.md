# Chunk Research: chunk_1d95d98d5a02_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 8718-12821

## Scope And Role

This chunk is the final large slice of the AMD Southern Islands / GFX 6.0 shader-mask header. It contains C preprocessor definitions only: 4,102 `#define` lines arranged as 2,051 `<REGISTER>__<FIELD>_MASK` macros and 2,051 matching `<REGISTER>__<FIELD>__SHIFT` macros. There are no functions, structs, enums, conditionals, mutable variables, or executable statements.

The API exposed by this slice is bitfield metadata for GFX 6.0 registers and packet/descriptor words. Consumers combine these masks and shifts with register offsets from `gca/gfx_6_0_d.h` and with helpers such as `REG_GET_FIELD()` / `REG_SET_FIELD()` or direct shift/mask expressions. The range starts in the middle of the SQ buffer-resource descriptor definitions, at `SQ_BUF_RSRC_WORD2__NUM_RECORDS_MASK`, and runs through the last visible data macro, `WD_DEBUG_DATA__DATA__SHIFT`, immediately before the file's closing `#endif`.

## APIs And Data Defined

The direct API is generated macro data with the pattern:

- `<REG>__<FIELD>_MASK`: a hexadecimal bit mask, usually with `L` suffix, identifying field bits in a 32-bit register or encoded word.
- `<REG>__<FIELD>__SHIFT`: the bit position used to align field values before insertion or after extraction.

Major visible families:

- `SQ_*` and `SQC_*` at lines 8718-10045 cover shader queue resources, SQC cache/configuration, SQ config/debug/error counters, instruction encodings, interrupt words, local-buffer counters, image/buffer resource descriptors, image sampler descriptors, SQ indexed access fields, performance counters, power throttle fields, instruction-format words, thread trace registers/trace-token words, wave state registers, and TTMP registers.
- `SX_*` and `SXIFCCG_*` at lines 10046-10423 cover shader export/debug busy state, SX interface clock-gating debug registers, and SX performance counters.
- `TA_*`, `TD_*`, `TCP_*`, `TCA_*`, `TCC_*`, and `TCI_*` at lines 10424-10947 cover texture address/data/cache blocks, clock-gating controls, cache addressing and channel steering, invalidation, error-detection counters, FIFO/credit/status fields, and texture/cache performance counters.
- `USER_SQC_BANK_DISABLE` at lines 10948-10955 exposes user SQC bank-disable fields for shader-bank selection by shader type.
- `VGT_*` at lines 10956-12817 covers vertex geometry/tessellation state: cache invalidation, status/debug registers, DMA/index/draw initiator controls, event initiators, FIFO depths, primitive grouping and vector formatting, GS/ES/HS/LS/VS stage controls, ring sizes and offsets, tessellation-factor controls, draw index bounds/counts, streamout configuration and buffer fields, VGT performance counters, and system configuration.
- `WD_DEBUG_DATA` at lines 12818-12819 exposes the whole-word data field for a work-distributor debug-data register.

Representative offset pairings visible in `gfx_6_0_d.h` include `mmSQ_BUF_RSRC_WORD3` at `0x23C3`, `mmSQ_THREAD_TRACE_*` offsets around `0x2380`-`0x23B1`, `mmTCP_ADDR_CONFIG` at `0x2B05`, `mmVGT_GS_MODE` at `0xA290`, and `mmVGT_SHADER_STAGES_EN` at `0xA2D5`. This chunk supplies field layout for those register names, not their addresses.

## Control Flow

There is no runtime control flow in this header chunk. The macros influence driver behavior when C code includes the header and uses the fields to build register values:

1. A Southern Islands consumer includes `gca/gfx_6_0_d.h` for `mm*` offsets and this file for field masks/shifts.
2. Code reads a 32-bit hardware register with a helper such as `RREG32(mmTCP_ADDR_CONFIG)` or takes a literal register-init value from a table.
3. The code extracts or updates a field using `REG_GET_FIELD()`, `REG_SET_FIELD()`, or explicit `(value & MASK) >> SHIFT` / `value << SHIFT` expressions.
4. Writes through `WREG32()`, golden-register application code, command-buffer setup, or power-management paths produce the actual hardware side effects.

An in-tree example is `gfx_v6_0_setup_tcc()` in `amdgpu/gfx_v6_0.c`, which reads `mmTCP_ADDR_CONFIG`, updates the `TCP_ADDR_CONFIG.NUM_TCC_BANKS` field, and writes `mmTCP_CHAN_STEER_HI/LO`. `amdgpu/si.c` also contains golden-register tables using `mmTCP_ADDR_CONFIG`, `mmTCP_CHAN_STEER_*`, `mmSQ_DED_CNT`, `mmSQ_SEC_CNT`, `mmSX_DEBUG_1`, `mmTA_CNTL_AUX`, `mmVGT_FIFO_DEPTHS`, and `mmVGT_GS_VERTEX_REUSE`.

## State And Data Effects

This chunk has no storage and mutates no state by itself. It describes hardware-owned state and packed command/descriptor state:

- Shader descriptors and instruction words: buffer/image/sampler descriptors, LDS/GDS/VMEM/TBUFFER/MIMG/MUBUF/MTBUF encodings, scalar/vector op formats, interpolation, exports, and interrupt payloads.
- Shader diagnostics and profiling: SQ/SQC error counters, DED/SEC metadata, local-buffer counters, 16 SQ performance counters, thread trace setup/status/token fields, wave status/mode/PC/EXEC/M0/TTMP fields, and debug status registers.
- Texture/cache memory path: TA/TD/TCP/TCC/TCA/TCI clocking, cache addressing, channel steering, invalidation, EDC counters, credits/FIFO depths, status, and performance monitors.
- Geometry pipeline: VGT cache invalidation, draw initiation, DMA/index registers, primitive grouping, shader-stage enablement, geometry-shader rings and output types, tessellation parameters, vertex reuse, streamout, performance counters, and extensive VGT debug-register fields.

The most important invariant is that a mask and its matching shift define the same bitfield. Consumers generally assume `(MASK >> SHIFT)` yields the maximum encodable value and that shifted values fit inside `MASK`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_d.h` is the matching address header. This chunk is field layout only; consumers need the `mm*` address constants from that file to access real registers.
- Direct include users visible in this tree are `amdgpu/gfx_v6_0.c`, `amdgpu/si.c`, `amdgpu/dce_v6_0.c`, `pm/legacy-dpm/si_dpm.c`, and `pm/legacy-dpm/si_smc.c`, each including both `gfx_6_0_d.h` and `gfx_6_0_sh_mask.h`.
- Register helper dependencies include `RREG32()`, `WREG32()`, `REG_GET_FIELD()`, `REG_SET_FIELD()`, and golden-register table application code elsewhere in the AMDGPU driver.
- ASIC-family coupling is strict. Similar macro names exist in later `gfx_7_*`, `gfx_8_*`, and `gc_*` headers, but field positions and available fields can differ.
- Some semantic names, especially SQ thread-trace token fields and instruction encodings, depend on enum/value definitions outside this chunk, such as Southern Islands enum headers and hardware documentation.

## Risks And Invariants

- Numeric fidelity is the primary risk. Any wrong mask or shift can silently corrupt hardware register programming, with failures ranging from bad performance-counter readings to invalid shader/geometry/cache configuration.
- Generated name spelling is part of the API. Consumers rely on exact token names, including awkward generated names such as fields ending in `_MASK_MASK` and misspellings such as `UNUNSED`; "cleanup" renames would break builds.
- Many registers have duplicate offsets in `gfx_6_0_d.h` because the same register word is interpreted through multiple packet or token layouts. Duplicate values are not necessarily errors.
- Full-width fields like `*_DATA_MASK 0xffffffffL`, `*_BASE_ADDRESS_MASK`, and whole-counter fields require 32-bit arithmetic expectations. Host type width and signedness should not be changed casually.
- Power, cache, and memory-addressing fields such as `SQ_POWER_THROTTLE*`, `TCP_ADDR_CONFIG`, `TCP_CHAN_STEER_*`, `TA/TD/TCC/TCA` clock-gating controls, and cache invalidation fields are operationally sensitive.
- Debug and trace fields are not harmless metadata. Incorrect `SQ_THREAD_TRACE_*`, `SQ_WAVE_*`, `SX_DEBUG_*`, or `VGT_DEBUG_*` layouts can break diagnostics or expose misleading low-level GPU state.
- VGT shader-stage, GS, tessellation, streamout, and index/draw fields affect command processor and graphics pipeline behavior. Mask drift here can produce rendering errors that are difficult to localize.

## Unresolved Cross-Chunk References

- Lines before 8718 contain the beginning of this header and the start of the `SQ_BUF_RSRC_WORD*` descriptor family, including `SQ_BUF_RSRC_WORD0`, `SQ_BUF_RSRC_WORD1`, and the file's include guard.
- The range begins mid-family at `SQ_BUF_RSRC_WORD2`; callers interpreting a complete buffer resource descriptor need the previous chunk for words 0-1.
- This chunk ends with the file's final data macros and closing `#endif`, but earlier chunks are needed for the full generated header context and all non-SQ/SX/texture/VGT register families.
- Exact register addresses, base selection, and duplicate-address interpretation are not in this chunk; they require `gfx_6_0_d.h`.
- Higher-level enum values for shader stages, primitive types, thread-trace token types, data/number formats, sampler modes, and instruction opcodes are outside this chunk.
