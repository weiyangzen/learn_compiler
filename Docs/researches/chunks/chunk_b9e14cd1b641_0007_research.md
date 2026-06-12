# Chunk Research: chunk_b9e14cd1b641_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 15153-17785

## Scope

This chunk is a generated AMD GC 12.0.0 register shift/mask header slice. It contains only preprocessor constants: 2,107 `#define`s, with 1,053 `__SHIFT` macros and 1,054 `_MASK` macros. There are no functions, types, structs, enums, include directives, conditionals, or executable statements in the requested range.

The range starts in the middle of graphics-engine/vertex-geometry register metadata, with the final mask for `GE_GS_FAST_LAUNCH_WG_DIM_1` visible before complete `VGT_*` and `GE_*` field groups. It then enters four address-block sections:

- `gc_gfx_cpwd_cpwd_cprs64dec`, covering CP MES, CP MEC, and CP GFX RS64 register fields.
- `gc_gfx_cpwd_cpwd_chdec`, covering channel arbitration, client credit, compression, compressor override, and CHC control/status fields.
- `gc_gfx_cpwd_cpwd_gl2dec`, covering GL2C and GL2A cache, address-match, credit, hashing, reset, and throttle fields.
- `gc_gfx_cpwd_cpwd_perfddec`, beginning the performance-counter field groups for CPG, CPC, CPF, GRBM, GE, and GC EA counters.

The chunk ends after `GC_EA_CPWD_PERFCOUNTER0_HI`; subsequent performance-counter groups continue in the next chunk.

## APIs And Data Defined

The public API surface is the generated macro naming contract:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a hardware field.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for the same field.

These constants are consumed by AMD GPU register helper macros and table builders that paste register and field tokens together. This chunk provides field layout metadata only; it does not provide register offsets or MMIO accessors. The matching address/offset definitions are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` and related generated register lists.

Representative field groups include:

- `CP_MES_CNTL`, with MES icache invalidation, pipe reset/active, halt, and step bits.
- `CP_MES_DC_OP_CNTL`, `CP_MEC_DC_OP_CNTL`, and `CP_GFX_RS64_DC_OP_CNTL`, with dcache invalidate, completion, bypass, and related operation bits.
- `CP_MES_PROCESS_QUANTUM_PIPE*`, with quantum duration, timer-expired, scale, and enable fields.
- `CP_*_RS64_EXCEPTION_STATUS`, with illegal-instruction, misaligned-address, page-fault, and instruction-address status fields.
- `CH_ARB_CTRL`, `CH_ARB_STATUS`, `CHA_CHC_CREDITS`, `CHA_COMPRESSION_MODE`, and `CHC_CTRL*`, describing channel arbitration, credits, compression policy, and status.
- `GL2C_CTRL*`, `GL2C_STATUS`, `GL2C_WBINVL2`, `GL2C_SOFT_RESET`, and `GL2C_EA_CREDITS_CTRL`, describing graphics L2 cache controls, flush/reset, status, compression, hashing, and EA credit fields.
- `GL2A_CTRL*`, `GL2A_CHANNEL_HASH_CTRL`, `GL2A_DISABLE`, and `GL2A_RESP_THROTTLE_CTRL`, describing GL2A arbitration, channel hashing, disable masks, and response throttling.
- `*_PERFCOUNTER*_LO/HI` and `*_LATENCY_STATS_DATA`, which expose full-width low/high counter and data fields.

## Control Flow

There is no local control flow. Runtime behavior emerges when GC 12.0.0 driver code includes this header and uses the macros through register access helpers.

Typical external flow is:

1. A GFX, KFD, MES, SDMA, GFXHUB, or initialization path selects a GC 12.0.0 register by name.
2. A helper macro expands a field token into this header's shift and mask constants.
3. The caller composes, extracts, or read-modify-writes a register value.
4. Hardware effects occur in the CP RS64/MES/MEC processors, command/channel fabric, GL2 cache, or perf counter block.

This chunk does not encode register sequencing, polling loops, delays, reset ordering, interrupt handling, or legal field values. Those rules live in consumer code and in the hardware register specification.

## State And Semantics

The represented state is hardware register layout rather than software storage. Every macro maps a named field to a bit position and mask. Many fields are full 32-bit values, including firmware-visible program-counter, interrupt, scratch, status, cause, address, timer, data, and performance-counter registers. Others are narrow control fields packed into command-processor, channel, or GL2 control registers.

The CP RS64/MES/MEC portion describes state for:

- RS64 entry points and trap vectors, including program counter starts, interrupt routine starts, and MTVEC low/high fields.
- Runtime control bits for icache invalidation, pipe reset/activity, halt, and single-step behavior.
- Interrupt enable/pending/data registers and RISC-style machine status/cause/bad-address/cycle/time/instret/vendor/arch IDs.
- General-purpose register low/high pairs, local aperture/base/mask registers, scratch apertures, and instruction/data cache operations.
- Repeated data-cache aperture windows `0-15` for MES and MEC, and two banks of `CP_GFX_RS64_DC_APERTURE*_BASE/MASK/CNTL` for GFX RS64.

The channel and GL2 portions describe state for:

- Arbitration busy flags, memory-pipe configuration, burst sizing, free-delay timers, and request/data credits.
- Compression overrides and bypass/write-compression-disable controls by client type.
- GL2C cache sizing, FIFO sizing, metadata behavior, miss/hit counters, writeback/invalidate/soft-reset controls, clock-gating overrides, compression/DCC behavior, hashing, discard/stall control, and supported compression schemes.
- GL2A address match controls, request/response/data credit safety values, channel hash bit selection, disable masks, and response throttling.

The perf-counter portion describes state as 32-bit low/high halves or full data registers for CPG, CPC, CPF, GRBM, GE1, GE2 distribution, and the first GC EA CPWD counter pair.

## Dependencies

Direct include users found in the repository include GC 12.0.0 GFX, MES, KFD, SDMA, IMU, GFXHUB, SOC, and AMDKFD integration paths such as `gfx_v12_0.c`, `mes_v12_0.c`, `kfd_mqd_manager_v12.c`, `kfd_device_queue_manager_v12.c`, `amdgpu_amdkfd_gfx_v12.c`, `sdma_v7_0.c`, `imu_v12_0.c`, `gfxhub_v12_0.c`, and `soc24.c`.

This chunk depends on:

- The surrounding header for include guards, generated-file context, and earlier/later register groups.
- `gc_12_0_0_offset.h` for corresponding register addresses or indices.
- AMD register helper macros that consume `<register>__<field>__SHIFT` and `<register>__<field>_MASK` names through token pasting.
- Hardware/firmware contracts for CP MES/MEC/GFX RS64, channel fabric, GL2 cache, and performance counters.

Related GC generation families, including older `gc_10_1_0_sh_mask.h` and `gc_11_5_0_sh_mask.h`, contain similarly named CP MES and GL2 field groups. That suggests cross-generation shared consumer patterns, but this chunk alone cannot prove semantic equivalence between ASIC generations.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit mask or shift error can corrupt neighboring hardware fields while still compiling cleanly.
- The chunk begins with an unmatched `_MASK` macro for `GE_GS_FAST_LAUNCH_WG_DIM_1`; its matching `__SHIFT` is in the previous chunk. Merged analysis must account for that boundary split.
- Repeated aperture groups must remain consistently generated. MES, MEC, and GFX RS64 each expose many `DC_APERTURE*_{BASE,MASK,CNTL}` groups, and the GFX RS64 groups are repeated for bank `0` and bank `1`.
- Several fields have direct processor-control side effects: reset, active, halt, step, icache/dcache invalidate, bypass, cache prime, and soft-reset bits should not be treated as ordinary configuration flags by consumers.
- Status and completion fields such as `*_ACTIVE`, `*_COMPLETE`, `*_PENDING_INTERRUPT`, `*_EXCEPTION_STATUS`, `REQ_ARB_BUSY`, `RET_ARB_BUSY`, `GL2C_STATUS`, and perf-counter values require read semantics not expressed by the macros.
- Compression, DCC, cache-policy, VMID, channel hashing, credit, and throttle fields affect memory-system behavior. Incorrect helper use can cause performance regressions, hangs, incorrect cache behavior, or lost compression.
- Reserved, spare, deprecated, and chicken-bit fields are present. Generated masks make them addressable, but safe values and write permissions are external to this header.
- Full-width `0xFFFFFFFFL` masks are intentional for data, address, interrupt, counter, and scratch fields. A checker should not flag them without register semantics.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the complete `GE_GS_FAST_LAUNCH_WG_DIM_1` shift/mask pair and broader GE/VGT grouping context immediately before line 15153.
- The next chunk is needed for the rest of `gc_gfx_cpwd_cpwd_perfddec`, beginning with `GC_EA_CPWD_PERFCOUNTER1_LO` and later GC EA/GL2 performance-counter groups.
- Register offsets, access paths, reset values, legal field encodings, read/write permissions, and write-one-to-clear behavior are not defined in this shift/mask chunk.
- Consumer sequencing for RS64 firmware control, MES/MEC/GFX pipe reset, cache invalidation, GL2 flush/reset, compression overrides, and performance-counter sampling must be resolved from driver code and hardware documentation outside this range.
- The generator input or authoritative register database is not visible here, so field meanings beyond names, shifts, and masks remain externally defined.
