# Chunk Research: chunk_3f9e26687964_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 9898-12409

## Scope

This chunk covers part of a generated AMD GC 12.1.0 register offset header. It contains preprocessor constants only: register-address macros and matching `*_BASE_IDX` macros, plus `// addressBlock` and `// base address` comments that group those macros by hardware decode block. There are no functions, structs, enums, executable statements, branches, loops, or direct MMIO accesses in this range.

The slice begins in the middle of `addressBlock: CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec` from line 9871, with the visible first line being `regWGS_COMPUTE_PGM_LO_BASE_IDX`. It then covers WGS, GL1, SE CAC, performance counter, power/clock, hypervisor, GCVM/GCMC/UTCL2, ATC L2, L2 TLB, PSP, and SQ indexed-register offset definitions. The slice ends inside the `gfx_se_sqind` indexed-register block at `ixSQ_WAVE_TTMP12`; later SQ indexed registers and the file's include-guard close are outside this chunk.

The chunk contains 2,392 `#define` lines: 1,218 register or indexed-register offset definitions and 1,174 `*_BASE_IDX` definitions. The count is uneven because the SQ indexed-register macros at the end do not use `*_BASE_IDX` companions and because the chunk starts on a `*_BASE_IDX` line whose matching offset macro is in the previous chunk.

## APIs and Entry Points

There are no C-callable entry points. The API exported by this chunk is the set of exact preprocessor tokens used by AMDGPU code and generated register helpers.

The main naming contracts are:

- `reg<NAME>` macros define numeric register offsets within an address block.
- `reg<NAME>_BASE_IDX` macros define the register base index used with generated AMD register access helpers; visible values are primarily `1`, while earlier file blocks use other base indices.
- `ixSQ_<NAME>` macros define SQ indexed-register offsets for the `gfx_se_sqind` address space and do not have visible `*_BASE_IDX` companions in this range.

Visible macro families include:

- `regWGS_*` for workgroup scheduler compute dispatch, microcode, suspend/resume, debugging, trap, watchdog, queue, configuration, and status state.
- `regGL1*`, `regGL1A*`, `regGL1C*`, `regGL1X*`, and `regGL1XA*` for GL1 arbitration, miss tracking, cache/debug controls, clock-gating controls, and performance counters.
- `regSE_*`, `regDIDT_*`, `regSPI_*`, `regSQ*`, `regTA*`, `regTD*`, `regTCP*`, `regSX*`, `regCB_*`, `regDB_*`, `regPC_*`, and `regPA_*` for shader-engine power/CAC/performance/control blocks.
- `regGCMC_*`, `regGCVM_*`, `regGCVML2_*`, `regGCUTCL2_*`, `regGCUTC_*`, `regUTCL1_*`, `regRMI_*`, `regGC_ATC_L2_*`, and `regGC_L2TLB_*` for virtual memory, GPU MMU, UTCL2/L2 TLB, ATC L2, RMI, translation/fault, apertures, and perf/debug state.
- `ixSQ_WAVE_*` and `ixSQ_DEBUG_*` for indexed SQ wavefront debug, state, status, allocation, TTMP, program counter, and exception/trap inspection.

## Address Block Inventory

Visible block boundaries and themes:

- Lines 9898-10028: tail of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, base address `0x31a00` from the previous chunk. This visible tail covers WGS compute program/dispatch/user-data, static-thread-management, relaunch, trap, queue, config, watchdog, debug, perf, and timestamp offsets.
- Lines 10031-10300: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_wgsdec`, base `0x31c00`, covering WGS interrupt/error, endian, generator base, ME1 microcode, suspend context save, DDID, RS64, FW, trap, config, watchdog, interrupt, queue, debug, and status offsets.
- Lines 10303-10356: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1dec`, base `0x33400`, covering GL1 arbitration, miss tracking, interface, cache control, and GL1X/GL1XC controls.
- Lines 10359-10478: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfonly_secacdec`, base `0x2f1c0`, covering SE CAC, DIDT, SPI/SQ/TA/TD/TCP/SX/CB/DB power and tuning controls, plus indexed CAC access registers.
- Lines 10481-10884: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_perfddec`, base `0x34000`, covering low/high performance counter result registers for GE2, SPI, SQG, SQ, TA, TD, TCP, SX, CB, DB, PC, PA, and GL1 instances.
- Lines 10887-11282: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_perfsdec`, base `0x36000`, covering performance-counter select and select1 registers for the same shader-engine subblocks.
- Lines 11285-11366: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pwrdec`, base `0x3c000`, covering GFX ICG clock controls, CGTT controls, SQ clock status, and GRBMH clock controls.
- Lines 11369-11380: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_sc_pwrdec`, base `0x3c344`, covering SC clock controls.
- Lines 11383-11396: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gl1_pwrdec`, base `0x3c364`, covering GL1C/GL1A/GL1XA ICG clock controls.
- Lines 11399-11414: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_hypdec`, base `0x3e000`, covering GL1 pipe steering, GRBMH remap, and user shader-rate configuration.
- Lines 11417-11426: `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmh_hypdec`, base `0x3ee80`, covering GRBMH WGP/RB SA remap controls.
- Lines 11429-11570: PF GCVM/UTCL2 blocks at bases `0xa000`, `0xa090`, and `0xa1d0`, covering VM system aperture defaults, fault status, GCVM L2 controls, protection fault defaults, range protection, fault interrupt/status, and L2 TLB status/retry controls.
- Lines 11573-12060: VC/VF GCVM and TLB blocks at bases `0xa210`, `0xa250`, `0xa5d0`, and `0xa5e0`, covering frame-buffer location, AGP apertures, MM hub controls, GCVM context 0-15 controls/page-table bases/range/fragment sizes, PCIE atomic capability, and atomic retry enablement.
- Lines 12063-12190: performance result/config blocks for GCMC/GCUTCL2, ATC L2, and L2 TLB at bases `0x35380`, `0x353c0`, `0x353f0`, `0x37b00`, `0x37b60`, and `0x37c50`.
- Lines 12193-12360: HV, ATC L2, L2 TLB, PSP, and shared VM blocks at bases `0x3e800`, `0x3e9f0`, `0x3eb20`, `0x3f900`, `0x3f950`, and `0x3fa00`, covering ATS, VM DRAM bounds, XGMI/GPUIOV, APT/cacheable/local system memory ranges, ATC L2 cache/fault registers, TMZ, translation bypass, IOMMU controls, fault controls, VF frame-buffer size offsets, local FB locks, and CAM ECC controls.
- Lines 12363-12409: `gfx_se_sqind`, base `0x0`, covering SQ indexed debug/status/wave state macros through `ixSQ_WAVE_TTMP12`.

## Control Flow

There is no executable control flow. The ordering is declarative and generated:

1. An address-block comment declares the hardware decode region and base address.
2. Register offset macros are emitted in ascending or hardware-defined order.
3. Most `reg*` offset macros are immediately followed by a matching `*_BASE_IDX` macro.
4. The final `ixSQ_*` indexed-register section emits indexed offsets without visible base-index companions.

Downstream control flow is outside this chunk: C code includes this header, passes these constants to AMDGPU register read/write helpers, and uses separate shift/mask headers for bitfield construction. This chunk does not encode access sequencing, polling loops, reset behavior, write-one-to-clear behavior, or field-level validation.

## State and Data Model

The represented state is GPU hardware register addressability, not software-owned mutable state.

Major visible state areas are:

- WGS compute state: program low/high addresses, dispatch packet and scratch bases, program resources, VMID, resource limits, destination/static thread management, temporary ring size, relaunch/wave restore, user data, trap/debug, microcode, suspend/resume, DDID, RS64, context, FW, queue, watchdog, interrupts, status, busy, and debug addresses.
- Shader-engine cache/control state: GL1 arbitration, interface, cache control, miss tracking, GL1X/GL1XC controls, and GL1 pipe steering.
- Power, CAC, and clock state: SE CAC controls, DIDT/SPI/SQ/TA/TD/TCP/SX/CB/DB tuning registers, GFX ICG and CGTT clock controls, SC clock controls, and GL1 clock controls.
- Performance state: performance counter low/high result registers and selector registers for GE2, SPI, SQG, SQ, TA, TD, TCP, SX, CB, DB, PC, PA, GL1A/GL1C/GL1XA/GL1XC, GCUTCL2, ATC L2, and L2 TLB.
- GCVM and memory-translation state: system and frame-buffer apertures, AGP bounds, context controls, page-table base start/end, context faults, protection ranges, PTE cache fragment sizes, VM hub controls, PCIE atomic capability, retry-on-atomic controls, ATS, XGMI/GPUIOV, IOMMU controls, translation bypass, fault controls, and local system memory/cacheable ranges.
- ATC L2 and L2 TLB state: cache data/control/status, bank masks, fault status/address, TMZ control, retry timeout status, reserved-space encoding status, CAM ECC control, and performance controls/results.
- SQ debug/indexed state: SQ local debug status/control, wave active/valid/mode/status/state, GPR/LDS/DVGPR allocation, instruction-buffer status, performance snapshot data and PC, exception/trap state, scratch base, hardware IDs, scheduler mode, XNACK state/mask, program counter, and TTMP registers.

The numeric values are offsets or indexed-register numbers, not complete CPU physical addresses. Consumers must combine them with the appropriate ASIC base-address mapping and access helper semantics.

## Dependencies

This chunk depends on generated AMD ASIC metadata for GC 12.1.0 and on the broader AMDGPU register-header convention.

Important dependency surfaces:

- The exact macro names are a compile-time API. In-tree users may reference these tokens directly or through generated helper macros.
- `reg*` macros rely on the paired `*_BASE_IDX` values and the address-block base definitions understood by AMDGPU register access code.
- `ixSQ_*` macros depend on indexed-register access paths rather than ordinary MMIO register access.
- Correct use often requires sibling generated headers, especially shift/mask headers for field positions and masks.
- Semantic access rules are not present here. Driver code or hardware documentation must provide whether a register is read-only status, writable control, write-one-to-clear, clear-on-read, indexed, per-instance, per-VMID, per-context, or fuse/topology dependent.
- Repeated GCVM context macros for contexts 0-15 depend on generated consistency. A wrong offset in one repeated context can compile cleanly while affecting only one VM context.

No local includes, preprocessor conditionals, type definitions, global variables, external library calls, or C functions are introduced by this line range.

## Risks and Edge Cases

- The chunk starts mid-block and mid-register pair: `regWGS_COMPUTE_PGM_LO` is above the requested range, while its `_BASE_IDX` is line 9898. A merged analysis must stitch this pair with the previous chunk.
- The chunk ends mid-`gfx_se_sqind`: `ixSQ_WAVE_TTMP13`, `ixSQ_WAVE_TTMP14`, `ixSQ_WAVE_TTMP15`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_EXEC_*` follow after line 12409, along with the include-guard close.
- Offset macros provide no type safety. Misusing an offset with the wrong access helper or base index can compile but read or write the wrong hardware register.
- Several blocks contain status, fault, interrupt, debug, control, and performance registers adjacent to each other. Treating status/fault registers like ordinary writable controls is a caller-side hazard not prevented by this header.
- VM, IOMMU, ATS, XGMI/GPUIOV, TMZ, translation-bypass, and fault-control offsets are correctness- and security-sensitive. Incorrect programming could affect memory isolation, address translation, page fault delivery, or virtualization behavior.
- WGS dispatch/program/scratch/user-data and trap/debug offsets are execution-sensitive. Incorrect writes could corrupt compute dispatch state or debugging/trap handling.
- Clock-gating, CAC, DIDT, and power-control offsets are power/performance sensitive and may require hardware-specific sequencing not visible in the generated macro list.
- Repeated performance counter and context register families have many near-identical names. Copy/paste mistakes in callers can compile while selecting the wrong counter, context, or subblock.
- The `reg..._BASE_IDX` values in this slice are mostly `1`; assuming that globally for the file would be wrong because earlier chunks contain base index `0` and later indexed blocks omit base indices.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_comp_wgsdec`, including the address-block comment at line 9871, base address `0x31a00`, and the missing `regWGS_COMPUTE_PGM_LO` offset paired with the first visible `_BASE_IDX`.
- Earlier chunks contain the file header, include guard, SDMA and prior GC register blocks, and any global ordering assumptions before this WGS tail.
- Next chunk context is needed for the remainder of `gfx_se_sqind`, including later TTMP, `M0`, `EXEC`, and any following SQ indexed-register definitions.
- Companion GC 12.1.0 shift/mask headers are outside this chunk, so field layouts for the visible offsets cannot be derived here.
- Driver call sites are outside this chunk. Any claim about reset values, legal programming sequences, instance selection, polling requirements, or side effects must be confirmed against callers or hardware documentation.

## Summary

This chunk is a generated register-offset API surface for AMD GC 12.1.0. It exports WGS, shader-engine, power, performance, GCVM, UTCL2/ATC/L2TLB, PSP, and SQ indexed-register constants. The main integration contract is exact macro spelling and numeric accuracy; the main analysis risks are the boundary-split WGS and SQ blocks, dense repeated VM/performance register families, and the absence of access semantics in the offset header itself.
