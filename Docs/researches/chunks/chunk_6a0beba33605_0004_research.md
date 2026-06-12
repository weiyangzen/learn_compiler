# Chunk Research: chunk_6a0beba33605_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 7493-9943

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.3 register offset header. It contains preprocessor constants only: register offset macros named `reg<REGISTER>` and paired `reg<REGISTER>_BASE_IDX` macros. There are no functions, types, storage objects, preprocessor conditionals, or executable statements in this range.

The visible range contains 2,411 `#define` lines: 1,205 register offset macros and 1,206 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `1`. The one-extra base-index macro is a chunk-boundary artifact: line 7493 is `regVGT_TF_RING_SIZE_BASE_IDX`, while the matching `regVGT_TF_RING_SIZE` offset is immediately before this chunk.

The chunk starts inside the already-open `gc_gfxudec` address block from the previous chunk, continues through complete or near-complete command processor, cache/hub, and performance-monitor blocks, and ends after the first two registers of `gc_grtavfs_grtavfs_dec`.

## APIs And Data Defined

This header exports compile-time constants used by AMDGPU GC 11.0.3 code to address graphics-core MMIO registers. The API surface is the macro naming convention:

- `reg<REGISTER>` gives a register offset value.
- `reg<REGISTER>_BASE_IDX` gives the SOC15 register base selector paired with that offset.

Visible address-block coverage:

- Continuation of `gc_gfxudec` at base address `0x30000`: geometry/front-end registers, PA/SC trap-screen and line-stipple state, SQ thread-trace userdata, SQC cache control, TA border-color base, DB occlusion counters, GDS direct/atomic/OA/streamout registers, SPI attribute rings, and related graphics-user offsets. This chunk covers 121 register offsets in this block, from `regVGT_HS_OFFCHIP_PARAM` at `0x224f` through `regSPI_ATTRIBUTE_RING_SIZE` at `0x2447`, plus a boundary-only base index for `regVGT_TF_RING_SIZE`.
- `gc_cprs64dec` at base address `0x32000`: 437 command-processor RS64/MES-era offsets, including `regCP_MES_*` program counter, interrupt vector, machine status/cause/timer/cycle, cache operation, doorbell, scratch, local aperture, performance counter, and general-purpose register macros; `regCP_MES_RS64_*` instruction/data-cache and aperture controls; `regCP_GFX_MDBASE_*` registers; and `regCP_GFX_RS64_*` ME/CE/HCI/BIU/interrupt and aperture register windows. Some names alias the same numeric offset, for example `regCP_MES_INTR_ROUTINE_START` and `regCP_MES_MTVEC_LO` both map to `0x2801`.
- `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, and `gc_gl1hdec`: GL1/GL1C/GL1I, CH/CHA/CHC/CHCG/CHI, GL2C/GL2A, and GL1H arbitration/control/status registers, including cache controls, arbitration controls, disallow controls, throttle controls, status, and perf-stall controls.
- `gc_perfddec` at base address `0x34000`: 282 performance counter data/result registers, mostly `*_PERFCOUNTER*_LO`, `*_HI`, and result-control or filter registers for CPG, CPGC, CPF, CPC, SQG, SQ, SPI, TD, TCP, TA, GCEA, GRBM, PA, SC, PC, GE, SX, RLC, GDS, GL1/GL2/cache, CB, DB, RMI, GCR, and GUS families.
- `gc_perfsdec` at base address `0x36000`: 304 performance counter select/config/control registers, including `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_CFG`, `*_FILTER`, and counter-control macros for CP, CPG/CPF/CPC, SQ/SQG/SPI, TD/TCP/TA/GCEA, GRBM, PA/PC/GE/SX/RLC/GDS/cache/CB/DB/RMI/GCR/GUS families. This block also includes RLC SPM controls such as ring base/size, write/read pointers, mux select registers, accumulator data/control/status registers, pause/status, clock counters, RSPM request/return registers, and GPU IOV performance counter access registers.
- `gc_gdfll_gdfll_dec` and `gc_gdfll_se_gdfll_dec`: EDC hysteresis control/status offsets for global and shader-engine GDFLL blocks.
- Start of `gc_grtavfs_grtavfs_dec`: `regGRTAVFS_RTAVFS_REG_ADDR` and `regGRTAVFS_RTAVFS_WR_DATA` at offsets `0x4b00` and `0x4b01`; the rest of this block follows in the next chunk.

The minimum visible offset macro in the requested range is `regVGT_HS_OFFCHIP_PARAM` at `0x224f`; the maximum visible offset macro is `regGRTAVFS_RTAVFS_WR_DATA` at `0x4b01`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no visible branching in the requested range. The only ordering is the generated register-map order:

1. Finish part of the graphics-user block inherited from the previous chunk.
2. Define the large CP RS64/MES register block.
3. Define GL1, command-hub, GL2, and GL1H control/status blocks.
4. Define performance-counter data/result offsets.
5. Define performance-counter select/config/SPM offsets.
6. Define small DFLL/AVFS-related blocks at the end of the range.

Runtime sequencing, polling, interrupt handling, cache flushing, performance sampling, and register read/write ordering are implemented by consumers such as AMDGPU GFX, IMU, and GFXHUB code, not by this macro-only header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware, write hardware, acquire locks, or modify driver state.

The constants indirectly affect hardware state whenever consumer code passes them to AMDGPU register access helpers. Incorrect offsets or base indexes in this range could misprogram:

- draw/geometry state such as VGT, GE, PA/SC, SPI, SQ, TA, DB, and GDS registers;
- MES/RS64 command processor firmware state, doorbells, scratch/local apertures, machine-status registers, interrupt vectors, cache controls, and CP aperture windows;
- cache and hub arbitration/throttle controls for GL1, GL2, GL1H, and CH blocks;
- performance counter data and select registers across most GC subblocks;
- RLC streaming performance monitor rings, mux selections, accumulators, clock counters, and RSPM handshakes;
- GDFLL/AVFS control/status paths beginning at the end of the chunk.

Because these are offsets rather than bit masks, the field-level meaning of each register depends on the matching shift/mask header.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h` provides field shift and mask definitions for the registers whose offsets are defined here.
- Local AMDGPU GC 11.0.3 consumers include this header together with the matching shift/mask header in `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`.
- SOC15 register access helpers depend on the `_BASE_IDX` value and the offset macro to compute actual MMIO addresses. All visible pairs route through base index `1`.
- Other GC offset headers in the tree reuse many of the same macro names and numeric offsets for nearby ASIC generations. Translation units must include the correct ASIC-family header to avoid conflicting or stale register definitions.
- The source appears generated from AMD register metadata. This chunk alone cannot verify that the offsets match the hardware database or the public silicon programming guide.

## Risks And Invariants

- Pairing invariant: each `reg<REGISTER>` offset should have exactly one adjacent `reg<REGISTER>_BASE_IDX`. Within this slice there is one visible boundary exception, `regVGT_TF_RING_SIZE_BASE_IDX`, whose offset macro is before line 7493.
- Base-index invariant: every visible `_BASE_IDX` is `1`. Changing a base index independently of its offset would send accesses through the wrong SOC15 base segment.
- Alias risk: several CP/MES symbols intentionally share numeric offsets, such as interrupt-routine names and architectural register aliases. Consumers may rely on either spelling; de-duplicating aliases mechanically could break source compatibility.
- Repetition risk: performance counter blocks are highly regular and span many subunits. Generation or manual-edit mistakes are hard to spot because names differ by counter number, subblock prefix, or `LO`/`HI`/`SELECT` suffix.
- Boundary risk: the chunk starts in the middle of `gc_gfxudec` and ends in the middle of `gc_grtavfs_grtavfs_dec`, so a chunk-only reader cannot infer complete block membership for the first and last register families without adjacent chunks.
- Hardware risk: CP RS64/MES, RLC SPM, cache arbitration, GDS, and performance counter registers are low-level control/status surfaces. Wrong offsets may cause firmware bring-up failures, stuck command scheduling, invalid performance telemetry, hangs during polling, or writes to unrelated GC registers.
- Synchronization risk: these offsets must remain synchronized with the matching `gc_11_0_3_sh_mask.h`, default-value headers, firmware expectations, and ASIC generation selection logic.
- Macro namespace risk: these unscoped preprocessor names become global in any including translation unit. Including incompatible GC-family offset headers together can create duplicate macro definitions or silently use offsets for the wrong ASIC generation.

## Unresolved Cross-Chunk References

- The `gc_gfxudec` address-block comment and base address appear before this chunk at lines 7144-7145. This chunk inherits that block until `gc_cprs64dec` starts at line 7738.
- `regVGT_TF_RING_SIZE_BASE_IDX` at line 7493 is visible, but its paired `regVGT_TF_RING_SIZE` offset is before the requested range.
- Earlier `gc_gfxudec` registers in the same logical block, including preceding CP/GRBM/VGT/GE setup registers, are outside this chunk.
- The `gc_grtavfs_grtavfs_dec` block continues after line 9943 with the `_BASE_IDX` for `regGRTAVFS_RTAVFS_WR_DATA` and additional `GRTAVFS` registers such as read-data, control/status, target frequency/voltage, reset, PSM, and clock controls.
- The following `gc_grtavfs_se_grtavfs_dec` block, later register blocks, and the final include-guard `#endif` are outside this chunk.
- Bit-level semantics, reset defaults, read/write side effects, status-poll meanings, and reserved-bit rules require the matching shift/mask and default headers plus consumer code; they cannot be derived from this offset slice alone.
