# Chunk Research: chunk_d127641e1290_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 7639-10062

## Scope

This chunk is a middle slice of the generated GFX10.1 register shift/mask header. It contains C preprocessor constants for bitfield positions and masks; it has no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the tail of `PA_SC_TILE_STEERING_CREST_OVERRIDE`, then covers complete address-block sections for `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and the beginning/middle of `gc_rbdec`. It ends mid-register in `GB_TILE_MODE24`: the `ARRAY_MODE`, `PIPE_CONFIG`, and `TILE_SPLIT` masks are visible, while the remaining `MICRO_TILE_MODE_NEW` and `SAMPLE_SPLIT` masks continue after this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- This range contains 2,176 visible `#define` lines. Most field definitions appear as a pair: one `__SHIFT` constant plus one `_MASK` constant for the same register field.
- Consumers use these names through token-pasting register helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` and `REG_GET_FIELD(value, REGISTER, FIELD)`.
- Numeric values are 32-bit bit positions and masks, usually written as hexadecimal literals with an `L` suffix for masks.

Major visible register groups:

- Tail of `PA_SC_TILE_STEERING_CREST_OVERRIDE`: only `SA_SELECT_MASK` and `FORCE_TILE_STEERING_OVERRIDE_USE_MASK` are in this range; the comment and shift/mask siblings begin before line 7639.
- `gc_sqdec`: shader queue and scalar/vector execution controls, including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQ_FIFO_SIZES`, `SQ_DSM_CNTL*`, `SH_MEM_BASES`, `SP_CONFIG`, `SQ_ARB_CONFIG`, `SH_MEM_CONFIG`, shader-rate controls, interrupt controls, SQG/SQC UTCL0 controls/status, trap base/address registers, four SQ watchpoint registers, thread-trace buffer/control/status/counter registers, indexed SQ access, SQ commands, time registers, load-balancer counters, EDC counters, write-exec address registers, and SQC miscellaneous config.
- `gc_shsdec`: `SX_DEBUG_1` plus many SPI shader processor/interpolator registers, including wave and phase controls, SPI config registers, DSM/EDC controls, wave limits, wave lifetime limit/status arrays, load-balancer/per-WGP counters, GDS/export/scoreboard buffer sizing, CSQ wave activity counters, and trap-screen address/GPR minima for P0 and P1.
- `gc_tpdec`: texture data/address controls such as `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_POWER_CNTL`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, and `TA_SCRATCH`.
- `gc_gdsdec`: global data share registers, including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, protection-fault reporting, VM protection-fault reporting, EDC counters, OA DED/PHY/pipe counters, DSM controls, and watchdog/CSB control.
- `gc_rbdec`: depth backend and graphics backend registers, including `DB_DEBUG*`, stutter controls, credit/watermark/fifo controls, RMI/BC GL2 cache control, exception and DFSM controls, foreground clock-gating controls, RB redundancy/backend disable, GB address/backend mapping, GPU ID, daisy-chain control, readback address config, and `GB_TILE_MODE0` through the partial `GB_TILE_MODE24`.

## Control Flow

There is no runtime control flow in this chunk. The macro values affect driver behavior only when included by C sources that build register values or decode register fields.

Typical consuming flow:

1. A GFX10.1 source includes `gc_10_1_0_offset.h` for register addresses and `gc_10_1_0_sh_mask.h` for field layout.
2. Code obtains a register address with helpers such as `SOC15_REG_OFFSET(GC, instance, mmREGISTER)`.
3. Code uses `REG_SET_FIELD`, `REG_GET_FIELD`, or related update helpers to compose or extract bitfields from a 32-bit register value using the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
4. The value is sent to MMIO accessors such as `RREG32`/`WREG32` or stored in KFD queue/MQD structures.

Wrong constants in this header do not change C control flow directly, but can silently redirect bit writes inside hardware registers, which changes scheduling, cache, trace, trap, texture, GDS, depth-buffer, or tiling behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data describing hardware register fields for the GC 10.1 ASIC contract.
- Hardware state influenced by consumers includes SQ/SQC cache and wave scheduling controls, LDS/SP behavior, shader memory bases and memory mode, trap/TMA/TBA addresses, SQ watchpoints, thread-trace buffers and status, UTCL0 invalidation and fault state, SPI wave lifetime and limits, texture block power/debug settings, GDS protection/EDC/error-injection state, DB debug/credit/fifo/cache settings, foreground clock gating, RB disable/redundancy, GB addressing, backend mapping, and tile-mode layout.
- Repeated arrays are important state surfaces: `SQ_WATCH0`-`SQ_WATCH3`, `SQ_THREAD_TRACE_BUF0`/`BUF1`, `SPI_WF_LIFETIME_LIMIT_0`-`9`, `SPI_WF_LIFETIME_STATUS_0`-`20`, `SPI_CSQ_WF_ACTIVE_COUNT_0`-`7`, and `GB_TILE_MODE0`-`24`.
- The `*_DSM_CNTL*` and EDC/OA definitions expose diagnostic and error-injection fields; consumers must distinguish debug/test paths from production configuration.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; this chunk only defines field layout, not MMIO offsets.
- Known in-tree include consumers include `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/sdma_v5_0.c`, and KFD files such as `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- Field macros depend on common AMDGPU register helper macros that paste `REGISTER` and `FIELD` tokens into the `REGISTER__FIELD__SHIFT`/`REGISTER__FIELD_MASK` names.
- Absolute register access depends on SOC15 base/offset infrastructure and MMIO helpers, not on this header alone.
- Similar generated headers for other GC/GFX generations contain related field names but are not interchangeable; field positions differ across ASIC versions.

## Risks And Invariants

- Exact field layout is the key invariant. A one-bit shift or mask error can compile cleanly while programming the wrong hardware field.
- Shift and mask pairs must stay synchronized. For example, a field shifted at bit `0x1f` must have a matching high-bit mask such as `0x80000000L`.
- Token names are API. Renaming a register or field macro breaks token-pasting consumers even if the numeric value is unchanged.
- This chunk begins and ends mid-register-family. Chunk-local completeness checks must allow missing siblings for `PA_SC_TILE_STEERING_CREST_OVERRIDE` at the start and `GB_TILE_MODE24` at the end.
- Repeated register families must preserve numbering and identical field shapes where hardware expects them. Copy/paste drift in `SQ_WATCH*`, `SPI_WF_LIFETIME_*`, `SPI_CSQ_WF_ACTIVE_COUNT_*`, or `GB_TILE_MODE*` would be easy to miss in review.
- Debug, fault, and error-injection fields such as DSM, EDC, protection-fault, trap, and thread-trace controls can affect stability or observability if used with the wrong polarity.
- Some masks intentionally occupy reserved or unused bits. Static analysis should not remove them as dead definitions without checking generated-header consumers and ASIC documentation.

## Unresolved Cross-Chunk References

- Lines before 7639 contain the rest of `PA_SC_TILE_STEERING_CREST_OVERRIDE`, including the comment and visible shift definitions for the masks at this chunk's start.
- Lines after 10062 contain the remaining `GB_TILE_MODE24` masks, `GB_TILE_MODE25` and later tile-mode definitions, and the rest of `gc_rbdec`.
- Register offsets, base-index data, and address-block base addresses are outside this chunk in `gc_10_1_0_offset.h` and SOC15 base infrastructure.
- The generated source database or hardware specification that explains field semantics, reserved bits, and legal values is not present in this chunk.
- Runtime use sites that decide when to program SQ, SPI, TA/TD, GDS, DB, RB, and GB registers are outside this header and must be inspected separately for behavioral control flow.
