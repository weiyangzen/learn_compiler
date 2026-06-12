# Chunk Research: chunk_a0ff13b3026a_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 30063-32612

## Scope

This chunk is a middle slice of the generated GC 11.0.0 shift/mask header. It contains C preprocessor bitfield definitions for graphics-core performance counter, perfmon, draw-window, and shader thread-trace registers.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The first part defines low/high result fields for many `*_PERFCOUNTER*_LO` and `*_HI` registers. The later part enters the `gc_perfsdec` address block and defines selector/control bitfields for CP/CPF/CPC/CPG, GRBM, GE, PA, SPI, PC, SQ/SQG, GCEA/GUS, SX, GDS, TA/TD/TCP, and the beginning of GL2C.

The chunk ends inside the `GL2C_PERFCOUNTER1_SELECT` definition: line 32612 includes `GL2C_PERFCOUNTER1_SELECT__PERF_SEL_MASK`, while the remaining masks for `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` are on following lines outside this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible range contains 2,132 `#define` directives across 415 register prefixes and 416 register/comment entries. There are 1,068 `__SHIFT` definitions and 1,064 `_MASK` definitions; the four-macro difference is caused by the chunk ending mid-register at `GL2C_PERFCOUNTER1_SELECT`.
- Result registers use full-width counter fields in repeated low/high pairs, usually `PERFCOUNTER_LO` or `PERFCOUNTER_HI` at shift `0x0` with mask `0xFFFFFFFFL`.
- Some aggregate result registers split a high word into a 16-bit counter and a 16-bit compare value, for example `GCEA_PERFCOUNTER_HI` and `GUS_PERFCOUNTER_HI` define `COUNTER_HI` at bits 0-15 and `COMPARE_VALUE` at bits 16-31.
- Common selector registers use a repeated four-counter encoding: `PERF_SEL` bits 0-9, `PERF_SEL1` bits 10-19, `CNTR_MODE` bits 20-23, `PERF_MODE1` bits 24-27, and `PERF_MODE` bits 28-31. Companion `SELECT1` registers commonly hold `PERF_SEL2`, `PERF_SEL3`, `PERF_MODE3`, and `PERF_MODE2`.
- Some blocks use narrower event selector fields. GRBM selectors use a 6-bit `PERF_SEL`; SQ/SQG selectors use 9-bit selector masks; RMI-like and some other selectors use block-specific selector widths elsewhere in the file.
- CP/CPF/CPC/CPG selector definitions use `SPM_MODE` and `CNTR_MODE` fields. The chunk also defines `CP_PERFMON_CNTL` fields for perfmon state, SPM perfmon state, enable mode, and sample enable.
- TCP-specific filtering fields define request/data filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN` cover buffer, flat, dimension, data/number format, software mode, sample count, opcode type, cache policy bits, compression enable, and request mode.
- GRBM selector fields expose global and per-shader-engine busy/clean masks. Global `GRBM_PERFCOUNTER0_SELECT` and `GRBM_PERFCOUNTER1_SELECT` include DB, CB, TA, SX, SPI, SC, PA, GRBM, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, and RMI mask bits. Per-SE `GRBM_SE0_PERFCOUNTER_SELECT` through `GRBM_SE6_PERFCOUNTER_SELECT` expose SE-local DB/CB/TA/SX/SPI/SC/PA/BCI/RMI/UTCL1/TCP/GL1CC/GL1H/PC/SEDC mask bits.
- SQ/SQG control definitions include shader-stage enable bits (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`), ME/pipe disable bits, VMID enable masks, force enable bits, sample-finish status, and shader thread-trace buffer/control/status/token fields.
- CP draw-window definitions expose object/counter fields, low/high window boundaries, and control bits for disabling low/high draw-window checks and selecting mode.

Major visible register families include:

- Performance counter result pairs for GE2, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RLC, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, CHA, and GUS.
- CP/CPF/CPC/CPG perfmon selectors, latency stat selectors, TC perf counter window selectors, draw object/window controls, and `CP_PERFMON_CNTL`.
- GRBM global and shader-engine perf counter selectors, including high selector masks for additional GL/SDMA/CH/PH/PMM/GUS busy sources.
- GE1 and GE2 perf counter selectors, including GE2 distribution and shader-engine selector groups.
- PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GDS, GCEA, TA, TD, TCP, and GL2C perf counter selector/control groups.
- SQ thread trace buffer base/size, trace control, execution mask, token mask, write pointer, status, and draw/marker/dropped counters.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code through compile-time macro expansion when programming GC 11.0.0 registers.

The typical consuming flow is:

1. A GC 11.0.0 implementation file includes `gc_11_0_0_offset.h` for register offsets and `gc_11_0_0_sh_mask.h` for fields.
2. Register helper macros select a register address with the offset macro.
3. Field helper macros combine `__SHIFT` and `_MASK` definitions to pack, clear, extract, or update individual hardware fields.
4. The resulting value is passed to MMIO helpers such as `RREG32`, `WREG32`, or SOC15 register read/write/update wrappers.

This chunk affects control flow indirectly. If a selector, control, or status bit is wrong, downstream perf counter setup, GRBM busy-source selection, SQ/SQG sampling, TCP filtering, draw-window gating, or thread tracing can program the wrong hardware field while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to manipulate GC hardware register state.
- Hardware state affected by consumers includes graphics performance counter result registers, event selector registers, SPM/perfmon state, TCP perf filtering, GRBM busy-source masks, shader-engine-local busy masks, shader-stage performance enablement, VMID-scoped SQ/SQG sampling, SQ thread-trace buffer/control/status registers, GCEA range/trigger controls, and draw-window counters.
- Low/high result macros describe readback state. Selector/control/filter macros describe programming state. Status macros describe polling/diagnostic state such as SQ thread-trace finish, write-error, busy, buffer-full, and packet-loss status.
- Field names and suffixes are part of the macro API. Consumers often form names by token pasting or use common helper patterns that expect exact `__SHIFT` and `_MASK` suffixes.

## Dependencies

- Direct include users of this generated mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `mes_v11_0.c`, `imu_v11_0.c`, `sdma_v6_0.c`, `gfxhub_v3_0.c`, `soc21.c`, `amdgpu_display.c`, KFD v11 queue/MQD code, and `display/amdgpu_dm/amdgpu_dm_plane.c`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Runtime register access depends on AMDGPU/SOC15 helpers and macros such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_STR`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related generated-register access wrappers.
- Higher-level behavior depends on the gfx v11, KFD, MES, IMU, SDMA, gfxhub, display, and debug/perf code that programs or reads these fields.
- Neighbor chunks in this same header define earlier and later GC fields, including the beginning of some families before line 30063 and the continuation of GL2C and later blocks after line 32612.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program or decode the wrong hardware field.
- Shift/mask pairs must stay synchronized. For each field, the mask must cover the field width at the declared shift. This is especially important for repeated selector layouts where many blocks look identical but some have narrower `PERF_SEL` masks.
- The repeated perf counter selector pattern is useful but not universal. Assuming every block has four selector fields or 10-bit selector masks would be wrong for GRBM, SQ/SQG, single-selector registers, and block-specific filter/control registers.
- The `*_LO` and `*_HI` result pairs are split 32-bit halves of larger counter values. Consumers that read 64-bit counters must still handle hardware ordering/latching outside this header.
- GRBM global selectors and per-SE selectors have different busy-source bit positions. Copying global masks into per-SE code, or vice versa, would compile but select the wrong busy source.
- TCP filter and filter-enable registers are tightly coupled. Updating `TCP_PERFCOUNTER_FILTER` fields without the matching `TCP_PERFCOUNTER_FILTER_EN` bits may leave intended filter criteria inactive.
- SQ and SQG control blocks look nearly identical. Code or audits must preserve whether a macro targets `SQ_` or `SQG_`, because those are different hardware blocks.
- Thread-trace buffer fields expose address, size, watermarks, modes, token inclusion/exclusion, write pointer, and status. Wrong field packing can corrupt trace capture, lose packets, point capture at the wrong buffer, or misread completion/error status.
- The file is generated. Manual edits are high risk unless tied to a documented hardware-register correction and kept consistent with offset headers and related ASIC variants.

## Unresolved Cross-Chunk References

- Lines before 30063 likely contain the start of the perf counter result-register region, including earlier GE2 distribution counters and other preceding blocks. This chunk starts at `GE2_DIST_PERFCOUNTER2_LO`, so the local GE2 result set is not complete.
- Lines after 32612 contain the rest of `GL2C_PERFCOUNTER1_SELECT`: visible shifts for `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` need the matching masks in the next chunk.
- The remainder of `gc_11_0_0_sh_mask.h` after this range contains later GL2C definitions and additional GC register fields, plus the closing include guard.
- Register offsets and base addressing require `gc_11_0_0_offset.h`; they cannot be resolved from this mask-only chunk.
- The generated source database for GC 11.0.0 registers is not visible here, so the authoritative reason for event selector widths, reserved gaps, and block-specific field differences remains external.
- Runtime semantics such as valid event IDs, counter-latching sequence, SPM mode meanings, thread-trace buffer ownership, and supported shader-engine count are defined by hardware documentation and consuming driver code outside this chunk.
