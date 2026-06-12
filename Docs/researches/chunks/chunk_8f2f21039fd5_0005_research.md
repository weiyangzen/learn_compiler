# Chunk Research: chunk_8f2f21039fd5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`  
Line range: 19052-21368

## Scope

This chunk is the final slice of the generated AMD GFX 8.1 GCA shift/mask header. It contains C preprocessor constants only: no functions, structs, runtime statements, or conditional branches inside the requested range. The visible API is a set of global `#define` symbols that describe bit masks and bit shifts for GFX 8.1 debug registers, performance counters, and DIDT power-control registers.

The range begins in the middle of `WD_DEBUG_REG7`: line 19052 contains only the trailing `wd_arb_se0_input_fifo_full__SHIFT`, while the matching `_MASK` and earlier `WD_DEBUG_REG7` fields are immediately before this chunk. The range ends at the file-level `#endif /* GFX_8_1_SH_MASK_H */`, so this chunk closes the include guard that was opened earlier in the file.

Within the requested range there are 2,315 `#define` lines across 126 register-prefix groups.

## APIs And Register Families

The exported API follows the generated AMD register-field naming convention:

- `<REGISTER>__<FIELD>_MASK` gives the bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position.

Major visible families:

- `WD_DEBUG_REG7..10`: work-distributor debug fields for shader-engine thread-group inputs, arbiter state and busy bits, pipe data-ready/ready-to-receive handshakes, TF/TTP FIFO status, patch/event/EOP flags, donut/patch switching, accumulated patch count, and TE output FIFO full/empty status for SE0..SE3.
- `IA_DEBUG_REG0..9`: input-assembler debug fields for IA busy state, DMA and high-priority DMA request paths, DMA input/mask/data/request FIFO status, DMA pipeline stages, read-request routing to MC/TC, pipe arbitration, pair-valid fields, event/EOP/null flags, group FIFO and DMA-group state, VGT/IA handshake state, interrupt/interrupt-pipe FIFOs, and draw/subdraw tracking fields.
- `VGT_DEBUG_REG0..36` with gaps: vertex-geometry/tessellation debug fields for pipe handshakes, thread/stream/primitive state, event/EOP/null flags, stream-out and VGT busy state, FIFO occupancy/status, CM state arrays, formatter state, ES/GS ring-buffer space, GS primitive/index counters, tessellation ring/edge/patch control state, and a final single `UNUSED` full-width field in `VGT_DEBUG_REG36`.
- `VGT_PERFCOUNTER*`, `IA_PERFCOUNTER*`, and `WD_PERFCOUNTER*`: performance-counter selector, mode, and 64-bit counter-value halves. VGT and IA counter 0 expose wider selector layouts with `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE`; counter 0 select1 exposes `PERF_SEL2/3` and `PERF_MODE2/3`. Other IA/WD selector registers are simpler `PERF_SEL` plus `PERF_MODE` layouts. Counter low/high data registers are full 32-bit fields.
- `VGT_PERFCOUNTER_SEID_MASK`: selector mask field for shader-engine identity or instance scoping in VGT performance counting.
- `DIDT_IND_INDEX` and `DIDT_IND_DATA`: full-width indirect index/data fields for DIDT access.
- DIDT blocks for `SQ`, `DB`, `TD`, `TCP`, and `DBR`: repeated dynamic-inductive-droop-throttling control layouts. Each block exposes `CTRL0` enable/reset/reference-clock/phase/clock-override bits, `CTRL1` min/max power fields, `CTRL2` max delta and interval fields, `CTRL_OCP` over-current power cap, and three weight registers packing `WEIGHT0..11` as 8-bit lanes.

## Control Flow

There is no runtime control flow. The compile-time flow is declarative:

1. Register fields are emitted as adjacent `_MASK` and `__SHIFT` macro pairs.
2. Register families are grouped by hardware block: WD debug, IA debug, VGT debug, VGT/IA/WD performance counters, then DIDT indirect/control/weight registers.
3. Repeated hardware instances are represented by repeated macro names with numeric suffixes or block prefixes, not loops.
4. The include guard closes at line 21368.

Consumers create executable behavior elsewhere by combining these constants with MMIO/register access helpers and the matching register-address macros. This chunk itself does not read, write, branch on, or validate any hardware state.

## State

The header does not own mutable C state. It encodes compile-time symbolic state for hardware register bit layouts:

- Debug-observation state for WD, IA, and VGT pipelines, including FIFO empty/full bits, data-ready/ready-to-receive handshakes, busy flags, arbiter states, pipeline stage latches, event/null/EOP/EOPG flags, and primitive/thread/patch counters.
- Performance-counter programming state, including event selectors, counter modes, performance modes, engine/instance selection, and 32-bit low/high counter-value halves.
- DIDT control state for several GPU sub-blocks, including enable/reset/reference-clock fields, phase offsets, min/max power thresholds, maximum power delta, short/long interval tuning, OCP maximum power, and 8-bit power weights.

Because these are global preprocessor names, an incorrect mask or shift affects every translation unit that includes this ASIC register contract. There is no type checking or range checking at the macro layer.

## Dependencies

- The matching register-address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_d.h`. It supplies addresses such as `ixWD_DEBUG_REG7`, `mmVGT_PERFCOUNTER0_SELECT`, `ixDIDT_SQ_CTRL0`, and `ixDIDT_DBR_WEIGHT8_11`; this chunk only supplies field positions and masks.
- The include guard, copyright/license header, and earlier register definitions are outside this chunk.
- AMDGPU register access helpers outside this file are needed to combine address macros with these field masks/shifts and to perform MMIO or indexed-register reads/writes.
- Hardware semantics such as reset values, read/write permissions, sticky status behavior, write-one-to-clear rules, side effects, and ASIC-variant applicability are not encoded here.
- Adjacent generated GCA headers (`gfx_8_0_sh_mask.h`, `gfx_7_2_sh_mask.h`, and related enum/default files) provide comparison context but are not substitutes for this GFX 8.1 bit layout.

## Risks And Edge Cases

- The chunk starts mid-register. `WD_DEBUG_REG7__wd_arb_se0_input_fifo_full__SHIFT` is visible at line 19052, but its `_MASK` macro is in the previous chunk at line 19051. A merged per-file report must reconnect that split pair.
- Some register numbering has gaps, for example visible VGT debug groups include `VGT_DEBUG_REG29`, then `VGT_DEBUG_REG31..34`, then `VGT_DEBUG_REG36`. This appears generated and should not be normalized by hand.
- Several fields are named `SPARE`, `UNUSED`, or numbered variants. They are addressable by macros but may be reserved hardware bits; driver code should avoid treating them as stable functional controls unless another source proves otherwise.
- Repeated layouts are similar but not always identical. For example, VGT and IA performance counter 0 selectors use wider/more complex selector fields than IA/WD counters 1..3, so consumers should not infer one generic layout from a neighboring register.
- Debug registers expose live pipeline/FIFO/status state. Misinterpreting a bit can lead to misleading diagnostics, hang triage, or performance-counter analysis even if normal rendering paths are unaffected.
- DIDT fields are power-management related. Incorrect masks for min/max power, interval size, OCP, or weights can affect throttling behavior if used by active programming code.
- Full-width masks such as `0xffffffff` must be handled with unsigned-width assumptions in consumers; sign extension or narrower temporary types can corrupt packed values.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `WD_DEBUG_REG7`, especially the `SE0VGT_WD_thdgrp_send_in`, `wd_arb_se0_input_fifo_re`, `wd_arb_se0_input_fifo_empty`, and `wd_arb_se0_input_fifo_full` definitions that precede line 19052.
- Earlier chunks: include guard opening, file metadata, and all register families before `WD_DEBUG_REG7`.
- External generated address header: `gfx_8_1_d.h` must be consulted to bind these mask/shift macros to MMIO or indexed-register addresses.
- External driver code: actual AMDGPU call sites that program or inspect these registers are outside this chunk, so this report cannot determine which fields are actively used on each GFX 8.1 ASIC path.
- Hardware register database or documentation: authoritative reset values, access types, side effects, and reserved-bit requirements are not visible in this source slice.
