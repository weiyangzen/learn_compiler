# Chunk Research: chunk_8936cc49b2f0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`
Line range: 2945-5871

## Scope

This chunk is a middle slice of the generated AMD GC 10.1.0 default-value header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, branches, loops, or direct MMIO operations.

The range defines 2,840 visible `#define` macros over 2,927 lines. It starts inside the `gc_gfxdec0` address block opened in the previous chunk, spans many complete GC address blocks, and ends inside the `sqind` indexed address block just before additional SQ and DIDT defaults continue in the next chunk.

## APIs And Data Defined

- The public API surface is a set of register reset/default constants named `<register>_DEFAULT`.
- `mm..._DEFAULT` macros describe memory-mapped GC register defaults.
- `ix..._DEFAULT` macros describe indexed-register defaults, mostly CAC, SPM, SQ wave, and DIDT-adjacent indexed register families in this range.
- All values are compile-time integer literals, usually 32-bit hexadecimal defaults. Most are `0x00000000`; the non-zero values encode hardware reset state, safe default selection values, default masks, clock/power-gating controls, performance-counter selectors, arbitration weights, or firmware-visible limits.
- Address-block comments are the only structural metadata. They preserve generated ordering and group the macros by hardware block.

Visible block coverage:

- Continuation of `gc_gfxdec0` from line 2945 through line 3524: viewport scissors and depth ranges, raster and screen extent controls, CP pipe/ring/VM identifiers, VGT/IA state defaults, CB/DB render state defaults, PA/CL viewport and user clip-plane defaults, SPI pixel-shader input controls, shader program resource defaults, SQ wave and shader state, GDS/GWS/OA state, and general graphics pipeline defaults.
- `gc_gfxudec`: CP user/data path defaults, end-of-pipe fence/report registers, streamout and primitive statistics counters, scratch registers, CP atomic/preop registers, CP DMA/PFP/ME controls, RB/IB offsets, indirect buffer preamble defaults, GRBM status/indexing, VGT TF ring sizing, GDS atom counters, and related command-processor visible state.
- `gc_cprs64dec`: MES command processor defaults, including MES program-counter start, MES control, pipe priorities, queue and doorbell defaults, per-pipe process quantum, and MES general-purpose register defaults.
- `gc_gusdec`: GUS arbitration, priority aging, queuing, quantization, DRAM/IO grouping, SDP credits/reserves/request control, performance counter result/status, error status, and FIFO/control defaults.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: GL1/CH/GL2 cache and channel defaults, including burst masks, burst controls, pipe steering, GL2C/GL2A address matching, writeback/invalidate default, compression-manager controls, and cache control defaults.
- `gc_perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, and `gc_gcatcl2perfddec`: performance-counter result/data register defaults, almost entirely zero.
- `gc_perfsdec`, `gc_gcvml2perfsdec`, and `gc_gcatcl2perfsdec`: performance-counter selector defaults for CP, SPI, SQ, TCP, GL2, GL1, CH, RMI, CHA, GUS, ATC L2, and VM L2 blocks. Many selector defaults are sentinel-like non-zero masks such as `0x000fffff`, `0x000003ff`, or SQ selector values `0x0000f000`.
- `gc_gcatcl2pfcntldec`, `gc_gcvml2pldec`, and related blocks: ATC L2 / VM L2 performance counter control, result, low/high result, and select defaults.
- `gc_rlcdec`, `gc_rlcrdec`, and `gc_rlcsdec`: RLC control, power management, GPM timers, load-balancing masks, clock-gating and light-sleep controls, SPM controls, interrupt disables, pace timers, scratch/stat registers, RLCS exception and auxiliary registers, soft-reset, power-brake, and UTCL2 controls.
- `gc_pwrdec`: CGTS and CGTT clock/power state defaults for shader arrays, WGP/CU lanes, SIMD/TATD/TCP controls, graphics clock tree controls, cache/CB/DB/RLC/GUS/PH clock controls, and GC CAC clock gating.
- `gc_hypdec`: hypervisor/SR-IOV related command processor instruction-cache base controls, MES local masks and bounds, GFX pipe priority, GRBM SR data, GC interrupt cookie pointer, RLC virtual-function timers, GPU IOV doorbell/mask/status defaults, clock controls, and interrupt disable defaults.
- `gc_sdma0_sdma0hypdec` and `gc_sdma1_sdma1hypdec`: SDMA VM context, VM hole, power status, register type masks, and hypervisor context defaults for both SDMA engines.
- `gc_gcvmsharedhvdec`: shared GCVM hypervisor defaults for VM/IOMMU flush, context override, context register storage, AGP base/top/bot, L2 protection fault status/address, physical address, PDE fault class, IOMMU control, and GCUTCL2 CGTT control.
- `gccacind` and `secacind`: GC and shader-engine CAC controls, override selectors/values, per-block CAC weight tables, stall/release/power-break LUTs, fixed pattern counters, and update status.
- `spmglbind` and `spmind`: global and per-shader-engine SPM sample-delay defaults for CP, GDS, GCR, GE, cache/channel, ATC/VM L2, SDMA, EA, shader-array, WGP, TA/TD/TCP, SQG, CBR/DBR, and other monitored blocks.
- `sqind`: first part of indexed SQ wave debug state defaults, including wave mode/status/trap status, hardware IDs, GPR/LDS allocation, PC, instruction word, IB debug/status, scheduler mode, VGPR offset, and TTMP0-TTMP11.

## Control Flow

There is no runtime control flow in this chunk. The macros affect runtime behavior only when included by AMDGPU code and substituted into register initialization, reset, diagnostic, or field-update logic.

The typical consuming flow is:

1. GC 10.1.0 code includes `gc_10_1_0_offset.h`, `gc_10_1_0_sh_mask.h`, and this `gc_10_1_0_default.h` header.
2. Offset macros identify register addresses; shift/mask macros identify bit fields; this header supplies reset/default values for those registers.
3. Consumer code may compare live hardware state against defaults, initialize a register from a default macro, or use a default as a base value before setting specific fields.
4. MMIO access is performed by AMDGPU helper macros and functions outside this header.

The only direct include found in this repository slice is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c`, which includes the GC 10.1.0 offset, shift/mask, and default headers together.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants model hardware reset/default state for GC pipeline, command processor, MES, cache, performance, RLC, power, hypervisor, SDMA, VM, CAC, SPM, and SQ wave debug registers.
- Non-zero defaults are the most semantically important state in this range. Examples include:
  - Graphics frontend defaults such as `mmPA_SC_MODE_CNTL_1_DEFAULT` = `0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT` = `0x000000ff`, `mmGRBM_GFX_INDEX_DEFAULT` = `0xe0000000`, screen extent min/max defaults, and GDS atom completion.
  - CP/MES defaults such as `mmCP_COHER_START_DELAY_DEFAULT` = `0x00000020`, `mmCP_DMA_CNTL_DEFAULT` = `0x00100020`, MES pipe priorities, per-pipe quantums, and selected MES GP defaults.
  - GUS, GL1, CH, and GL2 defaults for arbitration, burst control, pipe steering, address matching, compression/cache controls, and error/status reset values.
  - Performance selector sentinels and result-control values across CP, SPI, SQ, TCP, GL2, GL1, CH, RMI, CHA, GUS, ATC L2, and VM L2.
  - RLC defaults for control enable, GPM timer intervals, load-balancing masks, CGCG/CGLS ramp controls, dynamic power-gating status/request, interrupt disables, and pace timers.
  - Power/clock defaults for CGTS and CGTT registers, including repeated per-SA/per-WGP/per-CU values and many `0x00000100` clock-control defaults.
  - Hypervisor and SR-IOV defaults such as MES masks/bounds, RLC virtual-function timer intervals, GPU IOV masks/status, and interrupt-disable masks.
  - CAC weights and control defaults, especially `ixGC_CAC_CNTL_DEFAULT` and `ixSE_CAC_CNTL_DEFAULT` = `0x000001fe`, plus many per-block `0x00010001` weight values.
- If consumer code writes these defaults to hardware, the affected state spans command submission, graphics pipeline setup, cache/cache-coherency behavior, performance monitoring, RLC-managed power behavior, virtualization-visible registers, SDMA VM handling, VM/IOMMU fault tracking, CAC accounting, and SPM sampling.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` supplies the matching register offsets. This chunk names defaults but not addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h` supplies field shifts and masks for the same register generation. This chunk does not describe bit layout.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c` directly includes this header with the matching offset and shift/mask headers.
- SOC15/AMDGPU register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD` are outside this chunk. They are the runtime machinery that makes these generated constants useful.
- Hardware semantics for each literal come from AMD's GC 10.1.0 register specification and the generator that produced this file; the chunk has no explanatory comments beyond address-block labels.

## Risks And Invariants

- Numeric fidelity is the central invariant. A default-value typo can compile cleanly and still change hardware initialization, reset assumptions, or diagnostics.
- Macro names are API. Token-pasting and direct references depend on exact generated spellings such as `mm..._DEFAULT` and `ix..._DEFAULT`.
- This chunk is not a standalone header. It relies on the include guard and earlier address-block context from previous lines, and the closing `#endif` is after later chunks.
- Chunk-local address-block boundaries are incomplete: line 2945 is already inside `gc_gfxdec0`, and line 5871 ends before the `sqind` block completes.
- Most values are zero, so the small set of non-zero defaults are easy to overlook during review. They carry most of the behavioral meaning in this slice.
- Several defaults are all-ones masks, large masks, or sentinel selector values, for example `0xffffffff`, `0x7fffffff`, `0x000fffff`, and `0x000003ff`. Treating them as ordinary counter reset values may be wrong; many are disables, masks, invalid selectors, or full-width default bitmaps.
- `mmRLC_CGTT_MGCG_OVERRIDE_DEFAULT` is visibly defined as `0x10000ffff`, wider than 32 bits as written. This may be intentional generated data for a wider register representation, but any consumer that truncates defaults to 32-bit storage would lose the high bit.
- Repeated generated patterns are intentional and topology-sensitive. The CGTS WGP/CU defaults repeat across SA0/SA1 and WGP indices; deleting apparent duplication would remove real per-instance register defaults.
- Indexed `ix...` defaults have different access paths from `mm...` MMIO defaults. Consumers must not assume `ix` names can be used with ordinary MMIO register offsets without the relevant indexed-register access protocol.
- Performance counter defaults include selector sentinels and result controls; applying them during active profiling could disable, redirect, or invalidate measurements.
- RLC, CGTT, CGTS, CAC, and IOV defaults are power-management and virtualization sensitive. Incorrect defaults in these families can cause hangs, misreported VF state, broken clock gating, or invalid power-accounting behavior.

## Unresolved Cross-Chunk References

- Lines 1-2944 contain the file prologue, include guard, early SDMA defaults, and the beginning of `gc_gfxdec0`; this chunk starts mid-block at viewport scissor defaults.
- Lines 5872 onward continue `sqind` with TTMP12-TTMP15, M0, EXEC, flat scratch, XNACK mask, SQ interrupt words, and later DIDT defaults. The SQ wave debug block must be merged with the next chunk for a complete picture.
- The generated header's final `#endif` is outside this chunk.
- Register addresses and field layouts are unresolved here and require the matching `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h` files.
- Runtime use sites beyond the direct `gfxhub_v2_0.c` include require whole-tree consumer analysis; this chunk only proves the constants exported by the header.
